# 07 — Cross-Topic "Full Interview Round" Scenarios

> [!tip] إزاي تستخدم الملف ده؟
> في الـ Senior / Mid-Level interviews، الانترفيور مبيسألكش تعريفات منفصلة؛ بيديك **سيناريو إنتاجي كامل (Production / End-to-End Scenario)** يربط 5 أو 6 طبقات ببعض. هنا **10 سيناريوهات كاملة** مربوطة بمشروع `SkillHub` وملاحظاتك.

---

## Scenario 1: End-to-End Authenticated `POST /api/v1/courses/{courseId}/enroll` Request

> [!question] Interview Scenario
> **Trace what happens from the moment a `STUDENT` sends `POST /api/v1/courses/5/enroll` with a JWT until the JSON response returns, including: Filter Chain, Validation, Controller, Service, `@Transactional`, Unique Constraint, Event/Email, and Exception Handling.**

### Walkthrough (Step-by-Step)
1. **Tomcat & Filter Chain**: الطلب يدخل Embedded Tomcat ثم يمر على `JwtAuthFilter` (`OncePerRequestFilter`) اللي يقرأ `Authorization: Bearer <jwt>`، يستخرج الإيميل، يحمل `UserDetails`، يتأكد من `isTokenValid()`، ويحفظ `UsernamePasswordAuthenticationToken` في `SecurityContextHolder`.
2. **Authorization**: `SecurityFilterChain` + `@PreAuthorize("hasRole('STUDENT')")` يتأكد إن الطالب مسجل دخول ومعاه `ROLE_STUDENT` (لو لأ: `401` من `AuthenticationEntryPoint` أو `403` من `AccessDeniedHandler`).
3. **DispatcherServlet & Validation**: `DispatcherServlet` يوجه الطلب لـ `EnrollmentController`. `@Validated` على الكلاس يتحقق من `@Positive Long courseId` (لو سالب → `ConstraintViolationException` → `400` من `@RestControllerAdvice`).
4. **Service & `@Transactional`**: `EnrollmentController` يمرر `(courseId, authentication.getName())` لـ `EnrollmentServiceImpl.enroll()` (عليه `@Transactional`).
5. **Business Rules & DB**:
   - يتأكد إن `Course` موجود وحالته `PUBLISHED` (`ResourceNotFoundException` 404 / `BadRequestException` 400).
   - يتأكد إنه مش مسجل قبل كده (`existsByStudentIdAndCourseId` → `409 Conflict`)، ولو حصل Race Condition بين اتنين requests في نفس الملي ثانية، الـ DB `@UniqueConstraint` يرمي `DataIntegrityViolationException` ويتمسك في `GlobalExceptionHandler`!
   - يحفظ `Enrollment` (وبما إنه يرث `BaseEntity`، `AuditingEntityListener` يملى `createdAt` و`@PrePersist` يتحقق من `progressPercentage`).
6. **Async Event & Response**: يبعت `StudentEnrolledEvent` لـ `@TransactionalEventListener(AFTER_COMMIT)` + `@Async` عشان يبعت إيميل الترحيب بعد الـ Commit، ويرجع `201 Created` مع `ApiResponse<EnrollmentResponse>`.

```mermaid
sequenceDiagram
    participant C as Student (JWT)
    participant F as JwtAuthFilter
    participant Ctrl as EnrollmentController
    participant Svc as EnrollmentService (@Transactional)
    participant DB as PostgreSQL
    participant Ev as Async Listener

    C->>F: POST /api/v1/courses/5/enroll
    F->>F: Validate JWT & set SecurityContext
    F->>Ctrl: @PreAuthorize(STUDENT) & @Validated
    Ctrl->>Svc: enroll(5, email)
    Svc->>DB: Check Course PUBLISHED & not duplicate
    Svc->>DB: INSERT Enrollment (@UniqueConstraint)
    Svc->>Ev: publishEvent(StudentEnrolledEvent)
    DB-->>Svc: COMMIT
    Ev-->>Ev: Send Email (AFTER_COMMIT + @Async)
    Svc-->>Ctrl: EnrollmentResponse
    Ctrl-->>C: 201 Created (ApiResponse)
```

---

## Scenario 2: The Silent Cache + Draft Course Leak + N+1 Performance Crisis

> [!question] Interview Scenario
> **In production, `GET /api/v1/courses` is taking 4 seconds (71 SQL queries per 10 courses), AND a `DRAFT` course briefly appeared in `GET /api/v1/courses/5` for a student, AND when an instructor added a new lesson, the cached course still showed 0 lessons. Diagnose and fix all 3 issues.**

### Diagnosis & Fix
1. **71 SQL Queries (N+1 + `MultipleBagFetchException`)**:
   - السبب: `Course -> sections` و `Section -> lessons` الاتنين `LAZY`.
   - الحل: استخدم `@NamedEntityGraph("Course.details")` على `Course` لجلب `instructor` + `sections` في Query 1، وحط `@BatchSize(size = 25)` على `Section.lessons` لجلب الدروس في Query 2 (بدل `MultipleBagFetchException`).
2. **`DRAFT` Course Leak in Redis Cache**:
   - السبب: `@Cacheable(value = "course", key = "#id")` خزن الكورس في Redis حتى لما كان `DRAFT`!
   - الحل: أضف `unless = "#result.status.name() != 'PUBLISHED'"` على `@Cacheable`.
3. **Stale Cache When Lesson Added**:
   - السبب: `LessonService.createLesson()` عدل الـ DB بس معملش Evict لـ `CacheConstants.COURSE`!
   - الحل: أضف `@CacheEvict(value = CacheConstants.COURSE, key = "#courseId")` أو استخدم `CacheManager` جوه `LessonService`.

---

## Scenario 3: Why `@Transactional` Didn't Roll Back and Broke Production Data

> [!question] Interview Scenario
> **A developer wrote `registerAndEnroll()` (no `@Transactional`) which calls `this.saveUserAndEnroll()` (`@Transactional`). Inside `saveUserAndEnroll()`, a checked `IOException` is thrown after saving the `User` but before saving `Enrollment`. The `User` was still saved in PostgreSQL! Give ALL reasons why rollback failed.**

### Diagnosis & Fix
1. **Self-Invocation (`this.saveUserAndEnroll()`)**: النداء المباشر جوه نفس الكلاس تخطى الـ **CGLIB AOP Proxy**، فـ `@Transactional` اتجاهلت تماماً!
2. **Checked Exception (`IOException`)**: حتى لو اتنادت من بره عبر الـ Proxy، `@Transactional` افتراضياً بتعمل Rollback على `RuntimeException` و`Error` فقط — مش على `IOException`!
3. **الحل**: حط `@Transactional(rollbackFor = Exception.class)` على الميثود الخارجية (أو افصلها في Service تاني) عشان الـ Proxy يشتغل ويعمل Rollback على الـ Checked Exceptions.

---

## Scenario 4: The "Lost Update" & Connection Pool Exhaustion Under Load

> [!question] Interview Scenario
> **During a flash sale, 500 users hit `POST /enroll` simultaneously. The app calls an external Payment Gateway HTTP API *inside* the `@Transactional` method, AND two admins editing the same course price overwrite each other's changes. What breaks and how do you fix it?**

### Diagnosis & Fix
1. **Connection Pool (HikariCP) Exhaustion**: عمل HTTP call بطيء (2–3 ثواني) جوه `@Transactional` بيحجز DB Connection من HikariCP طول مدة الـ HTTP call! مع 500 طلب، الـ Pool (مثلاً 10 connections) هيخلص فوراً ويضرب `SQLTransientConnectionException: Connection is not available`.
   - **الحل**: اعمل الـ Payment HTTP call **بره** `@Transactional`، وافتح الـ Transaction فقط وقت القراءة والكتابة في الـ DB!
2. **Lost Update**: اتنين Admins عدلوا نفس الكورس في نفس الوقت.
   - **الحل**: أضف `@Version private Long version;` على `Course` (**Optimistic Locking**) ورجع `409 Conflict` في `GlobalExceptionHandler` لو حصل `ObjectOptimisticLockingFailureException`.

---

## Scenario 5: Stateless JWT Security + `401` vs `403` + IDOR Ownership Vulnerability

> [!question] Interview Scenario
> **Your React frontend gets a blank `403` page with no JSON body when sending an expired JWT, AND Instructor B just deleted Instructor A's course by guessing `/api/v1/courses/5`. Explain why both happened and fix them.**

### Diagnosis & Fix
1. **Blank 403 on Expired JWT**:
   - السبب: `JwtAuthFilter` شغال **قبل** `DispatcherServlet`، فـ `@RestControllerAdvice` مش بيشوف الأخطاء اللي جوه الفلتر! والافتراضي في Spring Security لو مفيش `AuthenticationEntryPoint` مخصص إنه يرجع `403`/`401` فاضي.
   - **الحل**: عرف `AuthenticationEntryPoint` (يرجع `401` JSON) و`AccessDeniedHandler` (يرجع `403` JSON) في `SecurityFilterChain.exceptionHandling(...)`.
2. **IDOR (Instructor B deleting Instructor A's course)**:
   - السبب: `@PreAuthorize("hasRole('INSTRUCTOR')")` بيتأكد من الـ Role بس، مش من الملكية!
   - **الحل**: استخرج `authentication.getName()` في الـ Controller وابعته للـ Service، وتأكد إن `course.getInstructor().getEmail().equals(email)` قبل الحذف (وإلا ارمي `UnauthorizedException`).

---

## Scenario 6: Stateful Singleton Bug + Prototype Injection Trap

> [!question] Interview Scenario
> **A developer creates a `@Component` `RequestTracker` with a `List<String> logs = new ArrayList<>()` field and injects it into `CourseService` (`@Service`). Under concurrent traffic, User A sees User B's logs. The developer tries fixing it by adding `@Scope("prototype")` on `RequestTracker`, but the bug STILL happens! Why?**

### Diagnosis & Fix
1. **السبب الأول**: `RequestTracker` و`CourseService` الاتنين `singleton` افتراضياً، فكل الـ Threads بتشارك نفس `List<String> logs` (وممكن يضرب `ConcurrentModificationException` كمان!).
2. **ليه `@Scope("prototype")` منفعش؟**: لأن `CourseService` نفسه `singleton`، فـ Spring حقن `RequestTracker` **مرة واحدة بس** وقت إنشاء `CourseService`!
3. **الحل**: خلي الـ Service **Stateless** (استخدم local variables جوه الميثود)، أو لو محتاج Request-scoped bean جوه Singleton استخدم `@Scope(value = WebApplicationContext.SCOPE_REQUEST, proxyMode = ScopedProxyMode.TARGET_CLASS)` أو `ObjectProvider<RequestTracker>`.

---

## Scenario 7: Flyway Checksum Mismatch + `ddl-auto` Disaster on Startup

> [!question] Interview Scenario
> **Your app crashes on production startup with `FlywayValidateException: Migration checksum mismatch for migration version 2`. Meanwhile, a junior dev suggests setting `spring.jpa.hibernate.ddl-auto=update` to bypass Flyway. Why did Flyway fail, and why is `ddl-auto=update` a terrible idea?**

### Diagnosis & Fix
1. **سبب فشل Flyway**: حد عدل ملف `V2__update_lessons_table.sql` بعد ما اتنفذ واتسجل الـ Checksum بتاعه في جدول `flyway_schema_history`.
2. **الحل**: ممنوع تعدل migration قديم! رجع `V2` زي ما كان، واكتب تعديلاتك الجديدة في `V3__...sql`.
3. **ليه `ddl-auto=update` خطر؟**: مبيمسحش أعمدة قديمة، مبيعرفش يعمل Data migration، وممكن يعمل Table locks غير متوقعة. الصح دايماً `ddl-auto=validate` مع Flyway.

---

## Scenario 8: `@PostConstruct` Calling `@Transactional` + Constructor Injection vs Field Injection

> [!question] Interview Scenario
> **On startup, `DataSeeder` has a `@PostConstruct` method that calls `this.seedCourses()` (annotated with `@Transactional`). Neither `@Transactional` works nor is `courseRepository` safe if field-injected. Why?**

### Diagnosis & Fix
1. **Bean Lifecycle**: الـ **AOP Proxy** (اللي بيشغل `@Transactional`) بيتعمل في `BeanPostProcessor.postProcessAfterInitialization()` — يعني **بعد** ما `@PostConstruct` يخلص! وكمان `this.seedCourses()` ده Self-invocation.
2. **الحل**: استخدم `ApplicationRunner` أو `CommandLineRunner` (بيشتغلوا بعد ما الـ Context والـ Proxies يجهزوا تماماً) مع حقن `SeedService` منفصل عبر **Constructor Injection** (`private final` + `@RequiredArgsConstructor`).

---

## Scenario 9: `@Valid` vs `@Validated` + Jackson `record` + MapStruct Mapping Failure

> [!question] Interview Scenario
> **Your `LessonController` endpoint `GET /courses/{courseId}/lessons?page=-1` accepts `-1` even though you put `@Min(0)` on `@RequestParam int page`. Also, your `Course` entity has `@Builder` extending `BaseEntity`, and `createdAt` is always `null` even with `@CreatedDate`. Fix both!**

### Diagnosis & Fix
1. **`@Min(0)` ignored on `@RequestParam`**: لأن `@Valid` بيشتغل على `@RequestBody` فقط، أما `@PathVariable` و`@RequestParam` محتاجين **`@Validated`** فوق كلاس `LessonController` نفسه!
2. **`createdAt` is `null` in `Course`**: سببين محتملين:
   - نسيان `@EnableJpaAuditing` في `JpaConfig` أو `@EntityListeners(AuditingEntityListener.class)` على `BaseEntity`.
   - استخدام `@Builder` بدل **`@SuperBuilder`** على `BaseEntity` و`Course`.

---

## Scenario 10: Microservices / External API + Spring AI Advisor + Resilience

> [!question] Interview Scenario
> **Your `SkillHub` platform integrates with an external LLM via Spring AI `ChatClient` to summarize lessons. How do you log token usage across all AI calls cleanly, avoid sending 50MB of course transcripts in the prompt, and protect your Spring Boot app if the LLM API hangs?**

### Diagnosis & Fix
1. **Cross-Cutting Logging**: استخدم Custom **`CallAdvisor`** (زي `TokenUsageAuditAdvisor` في ملاحظاتك) مع `ChatClient.Builder.defaultAdvisors(...)` — ده بيشتغل زي AOP / Filter حوالين كل طلب للـ LLM.
2. **Big Data Limit**: متعملش Prompt Stuffing! حول الدروس لـ **Embeddings** في Vector DB واستخدم **RAG** عشان تبعت الأجزاء المرتبطة بالسؤال بس.
3. **Resilience**: لو الـ LLM API وقع أو بطئ، استخدم **Timeout + `@CircuitBreaker` (Resilience4j)** عشان Thread pool بتاع Tomcat ميتقفلش وتقع المنصة كلها.
