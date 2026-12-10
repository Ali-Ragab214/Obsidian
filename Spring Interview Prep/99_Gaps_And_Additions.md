# 99 — Gaps & Additions (استكمال منهج الانترفيو الكامل)

> [!info] هدف الملف ده
> في **Phase 2 (Gap Analysis)** قارنا ملاحظاتك بمنهج انترفيو Spring Framework / Spring Boot الكامل. الملف ده بيشرح كل المواضيع اللي كانت ناقصة أو مختصرة بنفس أسلوب ملاحظاتك (مصري + مصطلحات إنجليزي + أمثلة خطوة بخطوة)، عشان بعد ما تذاكره متبقاش ناقصك أي نقطة.

---

## 1. Spring Boot AutoConfiguration Internals (`@Conditional*`)

> [!info] Not in your notes: added to complete the topic

### الفكرة ببساطة
في ملاحظاتك اتكلمت عن إن `@EnableAutoConfiguration` بتحمل Beans تلقائياً لما تضيف Starter. بس الانترفيور هيسألك: **إزاي Spring Boot بيعرف يختار أنهي Bean يعمله، وإمتى يتراجع لو أنت عملت Bean بنفسك؟**

1. **ملف التسجيل**: في Spring Boot 3، لما تضيف أي Starter، جواه ملف اسمه:
   `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`
   ده فيه قائمة بكل كلاسات الـ `*AutoConfiguration`.
2. **شروط التشغيل (`@Conditional*`)**:

| Annotation | معناه إيه؟ |
|---|---|
| **`@ConditionalOnClass(X.class)`** | شغل الـ Config ده **فقط** لو كلاس `X` موجود في الـ Classpath |
| **`@ConditionalOnMissingBean(X.class)`** | اعمل الـ Bean الافتراضي **فقط** لو المبرمج معملش Bean من نوع `X` بنفسه |
| **`@ConditionalOnProperty(...)`** | شغله **فقط** لو الخاصية دي قيمتها كذا في `application.properties` |

```java
@AutoConfiguration
@ConditionalOnClass(RedisOperations.class)
public class CustomRedisAutoConfig {
    @Bean
    @ConditionalOnMissingBean
    public RedisTemplate<Object, Object> redisTemplate() {
        return new RedisTemplate<>();
    }
}
```

🔗 مربوط بـ: [[02_Spring_Boot_AutoConfig_Starters#Q3 (Medium-Hard): How AutoConfiguration Works Internally (@Conditional*)]]

---

## 2. Spring Boot Profiles (`@Profile`)

> [!info] Not in your notes: added to complete the topic

### الفكرة ببساطة
في مشروع حقيقي، عندك 3 بيئات على الأقل: `dev` (جهازك)، `test`، `prod` (السيرفر الحقيقي).
- في `dev`: عايز `show-sql=true` و`ConsoleEmailService` يطبع الإيميل في الـ Terminal.
- في `prod`: عايز `show-sql=false` و`ddl-auto=validate` و`SmtpEmailService` يبعت إيميل حقيقي.

```yaml
# application.yml (المشترك)
spring:
  profiles:
    active: ${SPRING_PROFILES_ACTIVE:dev}
```

- بتعمل ملف `application-dev.yml` وملف `application-prod.yml`.
- تقدر تحط `@Profile("prod")` على أي `@Service` أو `@Configuration` عشان يشتغل في `prod` بس (أو `@Profile("!prod")` عشان يشتغل في كل البيئات ما عدا `prod`).

🔗 مربوط بـ: [[02_Spring_Boot_AutoConfig_Starters#Q6 (Medium): Spring Boot Profiles (@Profile & Multi-Environment Config)]]

---

## 3. Spring Boot Actuator & Health Probes

> [!info] Not in your notes: added to complete the topic

### الفكرة ببساطة
لما ترفع التطبيق على Docker أو Kubernetes، الـ Infrastructure محتاجة تعرف: هل التطبيق صاحي؟ وهل متوصل بالـ DB وRedis؟
بتضيف `spring-boot-starter-actuator`، فبيفتحلك Endpoints جاهزة:
- **`/actuator/health`**: بيرجع `{"status": "UP"}` (ولو الـ DB وقعت يرجع `503 DOWN`).
- **`/actuator/health/liveness`** و**`/readiness`**: لـ Kubernetes probes.
- **`/actuator/metrics`** و**`/actuator/prometheus`**: لمراقبة استهلاك الـ CPU، الـ Memory، وعدد الـ HTTP Requests.

> [!warning] قاعدة أمان
> متفتحش `*` في `management.endpoints.web.exposure.include` من غير ما تقفلها في `SecurityConfig` لـ `ROLE_ADMIN`، لأن `/actuator/env` و`/actuator/heapdump` ممكن يسربوا بيانات حساسة!

🔗 مربوط بـ: [[02_Spring_Boot_AutoConfig_Starters#Q7 (Medium-Hard): Spring Boot Actuator & Production Monitoring]]

---

## 4. Transaction Propagation & Isolation Levels

> [!info] Not in your notes: added to complete the topic

### أ) Transaction Propagation (لو ميثود `@Transactional` نادت ميثود تانية `@Transactional`)
1. **`REQUIRED` (الافتراضي):** لو فيه Transaction شغالة، ادخل فيها؛ لو مفيش، افتح واحدة جديدة. (لو الميثود التانية رمت Exception، الاتنين بيعملوا Rollback!).
2. **`REQUIRES_NEW`:** اركن الـ Transaction الحالية مؤقتاً، وافتح Transaction **جديدة مستقلة**. لو نجحت وعملت Commit، حتى لو الأولى فشلت وعملت Rollback، التانية خلاص اتحفظت! (ممتازة لـ `AuditLogService`).
3. **`MANDATORY`:** لازم يكون فيه Transaction شغالة قبلها، وإلا ارمي Exception.
4. **`NOT_SUPPORTED`:** وقف أي Transaction شغالة ونفذ الميثود من غير Transaction.

### ب) Isolation Levels (تتحكم في التداخل بين Transactions شغالة في نفس الوقت)

| Isolation Level | Dirty Read? | Non-Repeatable Read? | Phantom Read? | ملاحظات |
|---|---|---|---|---|
| `READ_UNCOMMITTED` | بيحصل ❌ | بيحصل ❌ | بيحصل ❌ | بيقرأ بيانات لسه متعملهاش Commit! |
| `READ_COMMITTED` | ممنوع ✅ | بيحصل ❌ | بيحصل ❌ | افتراضي في PostgreSQL |
| `REPEATABLE_READ` | ممنوع ✅ | ممنوع ✅ | بيحصل ❌ | افتراضي في MySQL InnoDB |
| `SERIALIZABLE` | ممنوع ✅ | ممنوع ✅ | ممنوع ✅ | أبطأ أداء (Locking عالي) |

### ج) `rollbackFor`
افتراضياً `@Transactional` بتعمل Rollback على `RuntimeException` و`Error` فقط. لو عندك Checked Exception زي `IOException` وعايزها تعمل Rollback، لازم تكتب:
`@Transactional(rollbackFor = Exception.class)`

🔗 مربوط بـ: [[04_Spring_Data_JPA_Transactions#Q7 (Hard): Transaction Propagation & Isolation Levels]]

---

## 5. Pessimistic Locking, HikariCP & Open-in-View (OSIV)

> [!info] Not in your notes: added to complete the topic

1. **Pessimistic Locking**: في ملاحظاتك اتكلمت عن `@Version` (**Optimistic Locking**). طب لو اتنين بيحاولوا يخصموا من نفس المحفظة (`Wallet`) في نفس اللحظة والتصادم عالي جداً؟ تستخدم Pessimistic Locking:
   ```java
   @Lock(LockModeType.PESSIMISTIC_WRITE) // Generates: SELECT ... FOR UPDATE
   Optional<Wallet> findByIdForUpdate(Long id);
   ```
2. **HikariCP**: الـ Connection Pool الافتراضي في Spring Boot (سريع جداً). فتح DB Connection غالي، فـ HikariCP بيحتفظ بـ Pool (مثلاً 10 connections جاهزين). لو فتحت `@Transactional` طويلة جداً (مثلاً فيها HTTP call خارجي لبوابة دفع!)، أنت كده بتحجز DB Connection عالفاضي وممكن الـ Pool يخلص والنظام يقف!
3. **OSIV (`spring.jpa.open-in-view`)**: في Spring Boot بيكون `true` افتراضياً، وده معناه إن Hibernate Session بيفضل مفتوح طول الـ Controller! ده بيخبي أخطاء `LazyInitializationException` ويسبب N+1 في الـ Controller ويحجز DB Connection وقت أطول. في الـ Production الأفضل تعطله: `spring.jpa.open-in-view=false`.

🔗 مربوط بـ: [[04_Spring_Data_JPA_Transactions#Q8 (Hard): Concurrency Control — Optimistic Locking (@Version) vs Pessimistic Locking & Soft Delete]]

---

## 6. Spring AOP Deep Dive (`@Aspect` & Pointcuts)

> [!info] Not in your notes: added to complete the topic

Spring AOP بيسمحلك تفصل الكود المتكرر (**Cross-Cutting Concerns**) زي الـ Logging، قياس الأداء، والـ Auditing عن الـ Business Logic:
- **Aspect**: الكلاس اللي فيه الـ Logic المشترك (`@Aspect @Component`).
- **Pointcut**: التعبير اللي بيحدد **فين** الكود هيشتغل (`@Pointcut("execution(* com.app.service.*.*(..))")`).
- **Advice**: **إمتى** الكود هيشتغل (`@Before`, `@AfterReturning`, `@AfterThrowing`, `@Around`).
- **JoinPoint / ProceedingJoinPoint**: النقطة اللي الميثود بتتنفذ فيها؛ في `@Around` لازم تنادي `joinPoint.proceed()` عشان الميثود الأصلية تشتغل وترجع نتيجتها.

🔗 مربوط بـ: [[06_AOP_Caching_Events_Testing#Q2 (Medium-Hard): Spring AOP Deep Dive (@Aspect, @Around, ProceedingJoinPoint, Pointcuts)]]

---

## 7. Async, Scheduling & Application Events

> [!info] Not in your notes: added to complete the topic

1. **`@EnableAsync` + `@Async`**: بتشغل الميثود في Background Thread (مثلاً إرسال إيميل). لازم تعرف `ThreadPoolTaskExecutor` عشان متستخدمش `SimpleAsyncTaskExecutor` الافتراضي.
2. **`@EnableScheduling` + `@Scheduled`**: تشغيل مهام دورية، مثلاً تنظيف التوكنات المنتهية كل يوم الساعة 2 بالليل (`@Scheduled(cron = "0 0 2 * * *")`)، أو `fixedRate` / `fixedDelay`.
3. **Application Events**: `ApplicationEventPublisher.publishEvent(event)` لفصل الـ Services عن بعض. واستخدام **`@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`** يضمن إن الـ Event ميتنفذش إلا لو الـ DB Transaction نجحت فعلاً!

🔗 مربوط بـ: [[06_AOP_Caching_Events_Testing#Q3 (Medium-Hard): @Async, @Scheduled & @TransactionalEventListener]]

---

## 8. Spring Boot Testing Slices

> [!info] Not in your notes: added to complete the topic

- **Unit Test (Mockito)**: `@ExtendWith(MockitoExtension.class)` + `@Mock` + `@InjectMocks`. سريع جداً ومبيقومش Spring.
- **`@WebMvcTest(CourseController.class)`**: بيقوم طبقة الويب فقط (Controllers, Filters, `@RestControllerAdvice`) مع `MockMvc` و`@MockitoBean` للـ Service.
- **`@DataJpaTest`**: بيقوم طبقة الـ JPA والـ Repositories فقط، وكل Test بيتعمله Rollback تلقائياً في الآخر.
- **`@SpringBootTest` + Testcontainers**: بيقوم التطبيق كله مع Docker container حقيقي لـ PostgreSQL/Redis لاختبار التكامل الكامل.

🔗 مربوط بـ: [[06_AOP_Caching_Events_Testing#Q4 (Medium-Hard): Spring Boot Testing Pyramid (@WebMvcTest vs @DataJpaTest vs @SpringBootTest vs Mockito)]]

---

## 9. Security Advanced: `AccessDeniedHandler`, CORS, JWT Revocation & OAuth2

> [!info] Not in your notes: added to complete the topic

1. **`AccessDeniedHandler` (403) vs `AuthenticationEntryPoint` (401)**: الأول بيشتغل لما يوزر مسجل دخول بس معندوش الصلاحية (`ROLE_STUDENT` داخل على `/admin`)، والتاني لما يكون مش مسجل دخول أصلاً.
2. **CORS (`CorsConfigurationSource`)**: لو الـ React Frontend شغال على `localhost:5173` والـ Spring Boot على `localhost:8080`، المتصفح هيمنع الطلب إلا لو فعلت `.cors(...)` في `SecurityFilterChain` وحددت `allowedOrigins`, `allowedMethods`, `allowedHeaders`.
3. **JWT Revocation & Refresh Tokens**: Access Token قصير (15 دقيقة) + Refresh Token مخزن في DB/Redis + Blacklist في Redis للـ Logout الفوري.
4. **OAuth2 / OIDC**: تفويض تسجيل الدخول لـ Provider خارجي (Google / GitHub / Keycloak) باستخدام Authorization Code Flow، حيث يأخذ التطبيق ID Token / Access Token موثوق.

🔗 مربوط بـ: [[05_Spring_Security_JWT#Q6 (Hard): AuthenticationEntryPoint (401) vs AccessDeniedHandler (403)]] و[[05_Spring_Security_JWT#Q8 (Hard): JWT Revocation (Logout) & Refresh Token Rotation]]

---

## 10. REST Idempotency, `PUT` vs `PATCH` & Microservices Communication

> [!info] Not in your notes: added to complete the topic

- **Idempotency**: تكرار نفس الطلب يدي نفس النتيجة (`GET`, `PUT`, `DELETE` = Idempotent؛ `POST` = غير Idempotent، محتاج Unique Constraint أو `Idempotency-Key` header).
- **`PUT` vs `PATCH`**: `PUT` استبدال كامل للـ Resource؛ `PATCH` تعديل جزئي لحقل معين (زي `publishCourse`).
- **Service-to-Service Communication**: في Spring Boot 3.2+ بنستخدم **`RestClient`** (Synchronous حديث بدل `RestTemplate`) أو **`WebClient`** (Reactive/Non-blocking) أو **OpenFeign**، ومعاهم **Resilience4j** (`@CircuitBreaker`, `@Retry`) عشان لو خدمة وقعت متوقعش النظام كله.

🔗 مربوط بـ: [[03_Spring_MVC_REST#Q6 (Medium): HTTP Methods, Idempotency & PUT vs PATCH]]
