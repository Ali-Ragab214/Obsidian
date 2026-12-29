# 06 — AOP, Redis Caching, Async/Events, Testing & Spring AI

> [!tip] إزاي تذاكر الملف ده؟
> الملف ده بيربط مواضيع الـ **Cross-Cutting Concerns** مع بعض: **Redis Caching** (بأمثلة `SkillHub` `CourseService` من ملاحظاتك)، **Spring AOP**, **Async & Events**, **Testing**, و**Spring AI**.

---

## Q1 (Medium-Hard): Spring Redis Caching (`@Cacheable`, SpEL `unless`, `@CacheEvict`, `@CachePut`)

> [!question] Interview Question
> **In `SkillHub`, `getCourseById(id)` is cached in Redis with `@Cacheable`. How do you prevent a `DRAFT` course from being cached and leaked, how do you avoid stale cache when `LessonService` adds a new lesson, and why does calling `getCourseById()` from another method in the same `CourseService` bypass the cache?**

### 1. Short Answer
Use **`@Cacheable(value = CacheConstants.COURSE, key = "#id", unless = "#result.status.name() != 'PUBLISHED'")`** so `DRAFT` courses are never stored in Redis (`unless` evaluates *after* the method returns, unlike `condition`). When `LessonService` or `SectionService` modifies a course's content, inject `CacheManager` or annotate with **`@CacheEvict`** / **`@Caching`** to evict stale course entries. Like `@Transactional`, Spring Cache uses an AOP Proxy, so **self-invocation (`this.getCourseById()`) bypasses the cache**.

### 2. Detailed Explanation
في ملاحظاتك `8-Caching Notes.md` و`9- test cache.md`، طبقت الكاش بشكل احترافي:
1. **`@Cacheable` vs `@CachePut` vs `@CacheEvict`**:
   - **`@Cacheable`**: لو النتيجة في Redis رجعها فوراً ومتدخلش الميثود؛ لو لأ، نفذ الميثود وخزن النتيجة.
   - **`@CachePut`**: **دايماً** نفذ الميثود وحدث الكاش بالنتيجة الجديدة (ممتاز في `publishCourse()`).
   - **`@CacheEvict`**: امسح من الكاش (`allEntries = true` أو `key = "#id"`) عند `update` أو `delete`.
   - **`@Caching`**: لو ميثود واحدة محتاجة تمسح أكتر من Cache في نفس الوقت (`COURSE` + `PUBLISHED`).
2. **الفرق بين `condition` و`unless`**:
   - `condition` بيتفحص **قبل** الميثود (فميعرفش `#result`).
   - `unless` بيتفحص **بعد** الميثود (فبيقدر يقرأ `#result.status.name() != 'PUBLISHED'`)!
3. **إزاي تتأكد إن الكاش شغال؟** (من `9- test cache.md`): حط `log.info("Fetching from DB")` جوه الميثود (لو مطبعش تاني مرة يبقى Cache Hit)، أو افتح `docker exec -it redis redis-cli` واكتب `keys *`، أو فعل `logging.level.org.springframework.cache=TRACE`.

### 3. Code Example

```java
@Service
@RequiredArgsConstructor
public class CourseServiceImpl {

    @Cacheable(
        value = CacheConstants.COURSE,
        key = "#id",
        unless = "#result.status.name() != 'PUBLISHED'" // Evaluates AFTER return; skips DRAFT!
    )
    public CourseResponse getCourseById(Long id) {
        // Hits DB only on cache miss
        return courseMapper.toResponse(courseRepository.findById(id).orElseThrow());
    }

    @Caching(evict = {
        @CacheEvict(value = CacheConstants.COURSE, key = "#id"),
        @CacheEvict(value = CacheConstants.PUBLISHED, allEntries = true)
    })
    public CourseResponse updateCourse(Long id, UpdateCourseRequest req) { ... }
}
```

### 4. Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Cache AOP Proxy
    participant R as Redis
    participant S as CourseServiceImpl
    participant DB as PostgreSQL

    C->>P: getCourseById(5)
    P->>R: GET course::5
    alt Cache Hit
        R-->>P: Return CourseResponse (DB skipped!)
    else Cache Miss
        P->>S: Execute getCourseById(5)
        S->>DB: SELECT * FROM courses WHERE id=5
        DB-->>S: Course (PUBLISHED)
        S-->>P: CourseResponse
        P->>R: SET course::5 (if unless is false)
    end
    P-->>C: Return CourseResponse
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** نسيان أن `CourseResponse` لازم يكون قابل للـ Serialization لـ Redis (إما `implements Serializable` للـ JDK serializer أو إعداد `GenericJackson2JsonRedisSerializer`)، أو نسيان عمل Evict من `SectionService`/`LessonService` لما درس يتعدل!
- **اللي الانترفيور بيختبره:** فهمك لمشاكل الـ **Cache Invalidation** والـ **Self-invocation Proxy**.

### 6. Source
- [[8-Caching Notes]]
- [[9- test cache]]

---

## Q2 (Medium-Hard): Spring AOP Deep Dive (`@Aspect`, `@Around`, `ProceedingJoinPoint`, Pointcuts)

> [!info] Not in your notes: added to complete the topic
> موضوع كتابة Custom `@Aspect` وPointcuts وAdvice types مضاف لاستكمال جانب Spring AOP. راجع [[99_Gaps_And_Additions#6. Spring AOP Deep Dive (@Aspect & Pointcuts)]].

> [!question] Interview Question
> **How would you implement a custom execution-time logger for all methods in your `service` package without modifying any service class? Explain `@Aspect`, Pointcut expressions, and the difference between `@Before`, `@AfterReturning`, and `@Around`.**

### 1. Short Answer
You create an **`@Aspect`** `@Component` class with a Pointcut targeting `execution(* com.skillhub..service.*.*(..))` and an **`@Around`** advice taking **`ProceedingJoinPoint`**. `@Around` wraps the target method (like a mini-filter), letting you record `System.currentTimeMillis()` before `joinPoint.proceed()`, catch/log exceptions, and log the elapsed time after `proceed()` returns.

### 2. Detailed Explanation
إحنا شوفنا Spring AOP شغال تلقائياً ورا `@Transactional` و`@Cacheable` و`@PreAuthorize`. بس في الانترفيو ممكن يسألك: "تكتب Aspect بنفسك إزاي؟"

| Advice Type | إمتى يشتغل؟ | هل يقدر يمنع الميثود أو يغير النتيجة؟ |
|---|---|---|
| `@Before` | قبل الميثود | لأ (إلا لو رمى Exception) |
| `@AfterReturning` | بعد ما الميثود تنجح وترجع قيمة | لأ |
| `@AfterThrowing` | لو الميثود رمت Exception | لأ |
| `@Around` | **حوالين** الميثود (قبل وبعد) | **أيوه!** عن طريق `joinPoint.proceed()` |

### 3. Code Example

```java
@Aspect
@Component
@Slf4j
public class PerformanceAspect {

    @Around("execution(* com.skillhub.application.service..*(..))")
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.currentTimeMillis();
        Object result = joinPoint.proceed(); // Executes the actual service method
        long elapsed = System.currentTimeMillis() - start;
        log.info("{} executed in {} ms", joinPoint.getSignature().toShortString(), elapsed);
        return result;
    }
}
```

### 4. Diagram

```mermaid
flowchart LR
    Caller["Controller"] --> Proxy["AOP Proxy"]
    Proxy --> Before["@Around: Start Timer"]
    Before --> Target["joinPoint.proceed() -> Service Method"]
    Target --> After["@Around: Log Elapsed ms"]
    After --> Caller
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** نسيان `return joinPoint.proceed();` جوه `@Around` (ساعتها الـ Service هيرجع `null` دايماً!).
- **اللي الانترفيور بيختبره:** قدرتك على فصل **Cross-Cutting Concerns** (Logging, Metrics, Auditing) باستخدام AOP.

### 6. Source
- [[18-Spring proxy]]
- [[99_Gaps_And_Additions#6. Spring AOP Deep Dive (@Aspect & Pointcuts)]]

---

## Q3 (Medium-Hard): `@Async`, `@Scheduled` & `@TransactionalEventListener`

> [!info] Not in your notes: added to complete the topic
> مواضيع `@Async` و`@Scheduled` وSpring Events مضافة لسد الفجوة في الـ Asynchronous processing. راجع [[99_Gaps_And_Additions#7. Async, Scheduling & Application Events]].

> [!question] Interview Question
> **When a student enrolls in a course (`enrollStudent()` inside `@Transactional`), you want to send a welcome email asynchronously WITHOUT slowing down the HTTP response AND ONLY IF the database transaction commits successfully. How do you achieve this with `ApplicationEventPublisher`, `@TransactionalEventListener`, and `@Async`?**

### 1. Short Answer
Publish a domain event (`StudentEnrolledEvent`) using `ApplicationEventPublisher` inside `enrollStudent()`. Handle it in a separate listener bean annotated with **`@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`** and **`@Async`** (with `@EnableAsync`). This guarantees the email is sent on a background thread **only after** the enrollment transaction commits — avoiding phantom emails if the DB rolls back, and keeping `SecurityContext` / `ThreadLocal` pitfalls in mind.

### 2. Detailed Explanation
ليه مننادي `emailService.sendAsync()` جوه `@Transactional` مباشرة؟
تخيل إن الإيميل اتبعت في Background Thread، وبعدها بـ 10ms حصل Error في الـ DB والـ Transaction عملت **Rollback**! كده الطالب وصله إيميل "مبروك الاشتراك" وهو أصلاً مش مسجل في الداتابيز!
الحل الاحترافي:
1. `EnrollmentService` يعمل `eventPublisher.publishEvent(new StudentEnrolledEvent(...))`.
2. `NotificationListener` عليه `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` + `@Async`.
3. **تنبيه مهم:** `@Async` بيشتغل بـ **AOP Proxy** على Thread جديد، يعني الـ `SecurityContextHolder` (اللي هو `ThreadLocal`) بيبقى فاضي جوه الـ Async thread، ونفس قاعدة الـ Self-invocation بتنطبق عليه!

### 3. Code Example

```java
// 1. Event record
public record StudentEnrolledEvent(String studentEmail, String courseTitle) {}

// 2. Publisher inside @Transactional Service
@Transactional
public void enrollStudent(Long courseId, String email) {
    enrollmentRepository.save(enrollment);
    eventPublisher.publishEvent(new StudentEnrolledEvent(email, course.getTitle()));
}

// 3. Listener runs AFTER DB commit on a background thread
@Component
public class EnrollmentNotificationListener {
    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handleEnrollment(StudentEnrolledEvent event) {
        // Send welcome email safely!
    }
}
```

### 4. Diagram

```mermaid
sequenceDiagram
    participant S as EnrollmentService (@Transactional)
    participant DB as PostgreSQL
    participant L as Listener (@Async + AFTER_COMMIT)

    S->>DB: INSERT Enrollment
    S->>S: publishEvent(StudentEnrolledEvent)
    S->>DB: COMMIT Transaction
    DB-->>L: Transaction Committed -> Trigger Listener on Async Thread
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** استخدام `@EventListener` العادي بدل `@TransactionalEventListener` (بيتفذ قبل الـ Commit)، أو نسيان `@EnableAsync` على كلاس `@Configuration`، أو عدم ضبط `ThreadPoolTaskExecutor` (الافتراضي `SimpleAsyncTaskExecutor` بيعمل Thread جديد لكل مهمة وممكن يخلص الـ Memory!).
- **اللي الانترفيور بيختبره:** تفكيرك في **Event-driven decoupling** وسلامة البيانات مع الـ Transactions.

### 6. Source
- [[99_Gaps_And_Additions#7. Async, Scheduling & Application Events]]

---

## Q4 (Medium-Hard): Spring Boot Testing Pyramid (`@WebMvcTest` vs `@DataJpaTest` vs `@SpringBootTest` vs Mockito)

> [!info] Not in your notes: added to complete the topic
> موضوع اختبارات Spring Boot (`@WebMvcTest`, `@DataJpaTest`, `@SpringBootTest`) مضاف لاستكمال الجزء العملي من الاختبارات. راجع [[99_Gaps_And_Additions#8. Spring Boot Testing Slices]].

> [!question] Interview Question
> **Compare pure Mockito unit tests (`@ExtendWith(MockitoExtension.class)`), `@WebMvcTest`, `@DataJpaTest`, and `@SpringBootTest`. Which one would you use to test `CourseController` validation/security rules vs `CourseRepository` custom JPQL queries?**

### 1. Short Answer
Use **pure Mockito (`@Mock` + `@InjectMocks`)** for fast Service-layer unit tests with zero Spring context. Use **`@WebMvcTest(CourseController.class)`** with `MockMvc` and `@MockitoBean` (`@MockBean`) to test HTTP routing, `@Valid` validation, `@RestControllerAdvice`, and security filters without starting JPA/DB. Use **`@DataJpaTest`** (with Testcontainers or H2) to test JPA entities, derived queries, and `@Query` JPQL against a real SQL engine. Reserve **`@SpringBootTest`** for full end-to-end integration tests because it loads the entire `ApplicationContext`.

### 2. Detailed Explanation

| Test Annotation | إيه اللي بيتحمل في الـ Context؟ | السرعة | الاستخدام الأمثل |
|---|---|---|---|
| `@ExtendWith(MockitoExtension.class)` | ولا حاجة من Spring | أسرع حاجة (ms) | `EnrollmentServiceTest`, `LessonServiceTest` |
| `@WebMvcTest` | Controllers + Filters + `@RestControllerAdvice` + Jackson | سريع | اختبار `@Valid`, Status Codes, JSON, `@PreAuthorize` |
| `@DataJpaTest` | Entities + Repositories + Hibernate + DB (Rollback تلقائي بعد كل Test!) | متوسط | اختبار `@Query`, `@EntityGraph`, Unique Constraints |
| `@SpringBootTest` | التطبيق كله بالكامل | بطيء | End-to-End Integration Tests |

### 3. Code Example

```java
@WebMvcTest(CourseController.class)
class CourseControllerTest {
    @Autowired private MockMvc mockMvc;
    @MockitoBean private CourseService courseService; // Mocked in Spring Context

    @Test
    void createCourse_invalidBody_returns400() throws Exception {
        mockMvc.perform(post("/api/v1/courses")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"title\":\"\"}")) // Blank title fails @Valid
                .andExpect(status().isBadRequest());
    }
}
```

### 4. Diagram

```mermaid
flowchart BT
    U["1. Unit Tests: Mockito (@Mock + @InjectMocks) - Fastest, Most Numerous"] --> S["2. Slice Tests: @WebMvcTest & @DataJpaTest"]
    S --> I["3. Integration Tests: @SpringBootTest + Testcontainers - Slowest"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** استخدام `@SpringBootTest` لكل Test بسيط (بيبطئ الـ CI/CD جداً)، أو اختبار `@DataJpaTest` على H2 في حين الـ Production شغال PostgreSQL بـ Native SQL خاص بـ Postgres (الأفضل **Testcontainers**).
- **اللي الانترفيور بيختبره:** معرفتك بـ **Test Slices** وكتابة اختبارات سريعة ومعزولة.

### 6. Source
- [[zzz-REST]]
- [[12-# Authentication Parameter في Spring Security]]
- [[99_Gaps_And_Additions#8. Spring Boot Testing Slices]]

---

## Q5 (Medium - Bonus): Spring AI (`ChatModel`, `ChatClient`, `Advisors` & RAG)

> [!question] Interview Question
> **In your `Spring Ai` notes, why does Spring AI provide `ChatClient` on top of `ChatModel`, how do Spring AI `Advisors` compare to Spring MVC Filters/AOP, and why can't you rely on Prompt Stuffing for large databases (leading to Embeddings/RAG)?**

### 1. Short Answer
`ChatModel` is the low-level provider abstraction (OpenAI, Ollama, Groq), whereas **`ChatClient`** provides a high-level fluent API (similar to `RestClient` / `WebClient`) with default system prompts and Advisors. **Advisors** (e.g., `SimpleLoggerAdvisor`, `SafeGuardAdvisor`, custom `CallAdvisor`) act like **AOP interceptors / Servlet Filters** around the LLM call to log tokens, enforce guardrails, or inject context. **Prompt Stuffing** fails for large data because LLMs have strict **context window limits** and **per-token billing**, so **RAG (Retrieval-Augmented Generation)** uses **Embeddings** and a Vector DB to retrieve only the most relevant chunks.

### 2. Detailed Explanation
ميزة قوية جداً لو اتسألت عن Spring AI في انترفيو حديث:
- **Flow**: `Controller -> ChatService -> ChatClient -> Advisors (Interceptor Chain) -> ChatModel -> LLM Provider`.
- **Advisors** بتغلف الـ `Prompt` قبل ما يروح للـ LLM والـ `ChatResponse` بعد ما يرجع (زي `TokenUsageAuditAdvisor` في ملاحظاتك).
- **Embeddings & RAG**: بدل ما تبعت 10,000 سطر في الـ Prompt (Prompt Stuffing)، بتحول النصوص لـ **Vectors (Embeddings)** وتبحث عن أقرب أجزاء لسؤال اليوزر وتبعتهم بس للـ LLM.

### 3. Code Example

```java
// From Spring Ai/implementation.md
@Service
public class ChatServiceImpl implements ChatService {
    private final ChatClient chatClient;

    public ChatServiceImpl(ChatClient.Builder builder) {
        this.chatClient = builder
                .defaultSystem("You are a helpful SkillHub assistant.")
                .defaultAdvisors(new SimpleLoggerAdvisor())
                .build();
    }

    public String ask(String userPrompt) {
        return chatClient.prompt().user(userPrompt).call().content();
    }
}
```

### 4. Diagram

```mermaid
flowchart LR
    App["ChatService"] --> CC["ChatClient"]
    CC --> Adv["Advisors Chain (Logger / SafeGuard / RAG)"]
    Adv --> CM["ChatModel (OpenAI / Ollama)"]
    CM --> LLM["LLM Provider"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** حقن `ChatClient` مباشرة كـ Bean بدل `ChatClient.Builder` (Spring Boot بيعمل auto-configure لـ `ChatClient.Builder` عشان تقدر تخصصه لكل Service).
- **اللي الانترفيور بيختبره:** هل فاهم الأنماط المعمارية جوه Spring AI (Abstraction, Interceptor/Advisor pattern, RAG).

### 6. Source
- [[2-ChatClient interface]]
- [[implementation]]
- [[6-Advisors]]
- [[5-Why we cant use prompt stuffing with Big Data]]
- [[4-Embeddings]]
