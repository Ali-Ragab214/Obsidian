# 03 — Spring MVC, REST APIs, Validation & Exception Handling

> [!tip] إزاي تذاكر الملف ده؟
> الملف ده بيغطي رحلة الـ HTTP Request من لحظة دخوله Tomcat لحد ما يرجع `ResponseEntity<ApiResponse<T>>`، مع أمثلة `CourseController`, `LessonController`, `AuthorController` من ملاحظاتك.

---

## Q1 (Easy-Medium): Full HTTP Request Lifecycle (`Tomcat` -> `Filter` -> `DispatcherServlet` -> `Interceptor` -> `Controller`)

> [!question] Interview Question
> **Trace the complete lifecycle of an incoming HTTP request in a Spring Boot web application. What is the difference between a Servlet `Filter` and a Spring `HandlerInterceptor`?**

### 1. Short Answer
The request hits the embedded **Servlet Container (Tomcat)**, passes through the **Filter Chain** (including Spring Security's `FilterChainProxy`), and reaches **`DispatcherServlet`** (the Front Controller). `DispatcherServlet` uses `HandlerMapping` to find the target Controller, runs **`HandlerInterceptor.preHandle()`**, invokes the `@RestController` method (converting JSON via `HttpMessageConverter` / Jackson), runs `postHandle()` / `afterCompletion()`, and sends the HTTP response back through the Filters.

### 2. Detailed Explanation
مهم جداً تفرق بين طبقتين: طبقة الـ **Servlet Container** وطبقة **Spring MVC**:

| Feature | Servlet `Filter` | Spring `HandlerInterceptor` |
|---|---|---|
| **التبعية** | جزء من Servlet API (Tomcat) — بيشتغل **قبل** `DispatcherServlet` | جزء من Spring MVC — بيشتغل **جوه** `DispatcherServlet` |
| **الوصول لـ Spring** | ميعرفش أنهي Controller هيتنادى | عنده `HandlerMethod` (يعرف الـ Controller والميثود والـ Annotations) |
| **أشهر استخدام** | **Spring Security (JWT Auth)**، CORS، Request Logging | قياس وقت تنفيذ الـ Controller، فحص Annotations مخصصة، Audit logging |

لو Request اتمنع في الـ **Filter** (مثلاً JWT غلط → 401)، الـ Request **مبيوصلش أصلاً** لا لـ `DispatcherServlet` ولا لـ `Controller` ولا لـ `@RestControllerAdvice`!

### 3. Code Example

```java
// Filter: runs BEFORE DispatcherServlet (e.g., Logging or JWT Auth)
@Component
public class SimpleLoggingFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        System.out.println("1. Filter before DispatcherServlet: " + req.getRequestURI());
        chain.doFilter(req, res); // Pass to next filter or DispatcherServlet
    }
}
```

### 4. Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant T as Tomcat (Servlet Container)
    participant F as Filters (Security / Logging)
    participant DS as DispatcherServlet
    participant I as HandlerInterceptor
    participant Ctrl as @RestController

    C->>T: HTTP Request
    T->>F: Enter FilterChain
    F->>DS: Forward to DispatcherServlet
    DS->>I: preHandle()
    I->>Ctrl: Invoke Controller Method (Jackson converts JSON)
    Ctrl-->>I: Return ResponseEntity
    I-->>DS: postHandle() / afterCompletion()
    DS-->>F: Return through Filters
    F-->>C: HTTP Response
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** إن المرشح يفتكر إن `@RestControllerAdvice` بيمسك الـ Exceptions اللي بتحصل جوه `JwtAuthFilter`. الصح: الـ Filter شغال قبل `DispatcherServlet`، فمحتاج `AuthenticationEntryPoint` أو `HandlerExceptionResolver` عشان ترجع JSON نظيف.
- **اللي الانترفيور بيختبره:** فهمك المعماري الدقيق لترتيب الطبقات في Spring Web.

> [!tip] Follow-up Questions
> - **Follow-up:** How does `@RestController` tell Spring to return JSON instead of looking for an HTML view? → Leads to [[#Q2 (Easy): @RestController, @PathVariable vs @RequestParam & Unified ApiResponse]].

### 6. Source
- [[🧠 1-رحلة الـ Request داخل Spring MVC + Servlet Container1]]
- [[2-spring/05-spring-security/roadmap-notes/1-]]
- [[3-FILTERS]]

---

## Q2 (Easy): `@RestController`, `@PathVariable` vs `@RequestParam`, & Unified `ApiResponse`

> [!question] Interview Question
> **What does `@RestController` combine, when do you use `@PathVariable` vs `@RequestParam`, and why wrap your responses in `ResponseEntity<ApiResponse<T>>` instead of returning raw objects or `Page<T>` directly?**

### 1. Short Answer
`@RestController` combines `@Controller` and `@ResponseBody`, telling Spring MVC to serialize return values directly to JSON/XML via `HttpMessageConverter` rather than resolving a view template. `@PathVariable` identifies a specific resource in the URI path (`/courses/{id}`), whereas `@RequestParam` is used for optional filtering, sorting, or pagination (`?page=0&size=10`). Wrapping responses in `ResponseEntity<ApiResponse<T>>` gives you full control over HTTP status codes/headers while keeping a consistent JSON envelope (`success`, `message`, `data`, `timestamp`) for both success and error responses.

### 2. Detailed Explanation
في مشروع **SkillHub** (`Courses_Pilot`)، استخدمنا التصميم ده في `CourseController` و`AuthorController`:
- **`@PathVariable`**: جزء أساسي من هوية الـ Resource (`GET /api/v1/courses/15`). لو مش موجود، الـ URL كله غلط.
- **`@RequestParam`**: معايير اختيارية أو فلترة (`?page=0&size=10&lang=en`) وتقدر تحط ليها `defaultValue` أو `required = false`.
- **`ResponseEntity` + `ApiResponse<T>`**:
  - `ResponseEntity` بيتحكم في **الـ HTTP Layer** (Status Code زي `201 Created` أو `204 No Content` + Headers).
  - `ApiResponse<T>` بيتحكم في **شكل الـ JSON Body** عشان الـ Frontend (React) يلاقي نفس الشكل دايماً سواء الطلب نجح أو فشل.

### 3. Code Example

```java
@RestController
@RequestMapping("/api/v1/courses")
@RequiredArgsConstructor
public class CourseController {

    private final CourseService courseService;

    // @PathVariable identifies the resource; @RequestParam filters/paginates
    @GetMapping("/{id}")
    public ResponseEntity<ApiResponse<CourseResponse>> getCourse(
            @PathVariable Long id,
            @RequestParam(defaultValue = "en") String lang) {
        CourseResponse data = courseService.getCourseById(id, lang);
        return ResponseEntity.ok(ApiResponse.success("Course fetched", data));
    }

    @PostMapping
    public ResponseEntity<ApiResponse<CourseResponse>> createCourse(
            @Valid @RequestBody CourseRequest request) {
        CourseResponse created = courseService.createCourse(request);
        return ResponseEntity.status(HttpStatus.CREATED)
                .body(ApiResponse.success("Course created", created));
    }
}
```

### 4. Diagram

```mermaid
flowchart LR
    Resp["ResponseEntity<ApiResponse<T>>"] --> HTTP["HTTP Layer: Status (200/201/404) + Headers"]
    Resp --> Body["JSON Body: ApiResponse<T>"]
    Body --> Fields["success: true/false | message | data: T | timestamp"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** إرجاع `200 OK` عند إنشاء Resource جديد بـ `POST` (الأصح `201 Created`) أو إرجاع Body مع `204 No Content`.
- **اللي الانترفيور بيختبره:** التزامك بمعايير RESTful API design.

### 6. Source
- [[62- which of the following are part of @RestController => @Controller , @ResponseBody , @Component and why ?]]
- [[9-@Pathvariable and @RequestParam]]
- [[7-Response Entity and API Response]]
- [[3-Response Entity]]

---

## Q3 (Medium): DTO Pattern, MapStruct vs Manual Mapping & Separation of Concerns

> [!question] Interview Question
> **Why should you never expose JPA `@Entity` classes directly from your `@RestController`, and how do you separate Input DTOs, Output DTOs, and Mappers (like MapStruct) across layers?**

### 1. Short Answer
Exposing JPA entities directly leaks sensitive fields (like `password`), triggers `LazyInitializationException` or infinite JSON recursion on bidirectional relations, and tightly couples your public API contract to your database schema. You should use separate **Request DTOs** (with validation rules) and **Response DTOs** (often Java `record`s), converting between them in the Service layer via **MapStruct** (compile-time generated, type-safe) or a dedicated Mapper class.

### 2. Detailed Explanation
تخيل لو `UserController` رجع `User` Entity مباشرة:
1. الـ `password` المشفر هيطلع في الـ JSON! (كارثة أمنية).
2. لو `Course` فيه `@OneToMany List<Section> sections` و`Section` فيه `@ManyToOne Course course`، **Jackson** هيدخل في Infinite Loop (`StackOverflowError`) أو هيضرب `LazyInitializationException`.
3. لو غيرت اسم عمود في الـ DB، الـ API هيتكسر للـ Frontend والموبايل!

**ليه MapStruct بدل Manual Builder أو ModelMapper؟**
- `ModelMapper` بيستخدم Reflection في الـ Runtime (بطيء ومش بيكتشف الأخطاء بدري).
- **MapStruct** بيولد كود Java عادي وقت الـ **Compile-time** (`CourseMapperImpl` عليه `@Component`)، يعني سريع جداً ولو نسيت field أو غيرت نوعه بيديك Compile Error أو Warning فوراً.

### 3. Code Example

```java
// Input DTO (validated)
public record CourseRequest(
        @NotBlank String title,
        @Positive BigDecimal price
) {}

// Output DTO (immutable, hides internal DB fields)
public record CourseResponse(Long id, String title, BigDecimal price, UserResponse instructor) {}

// MapStruct Mapper (compile-time generated Spring Bean)
@Mapper(componentModel = "spring", uses = UserMapper.class)
public interface CourseMapper {
    Course toEntity(CourseRequest request);
    CourseResponse toResponse(Course entity);
}
```

### 4. Diagram

```mermaid
flowchart LR
    Client["Client JSON"] --> ReqDTO["CourseRequest DTO"]
    ReqDTO --> Ctrl["Controller (@Valid)"]
    Ctrl --> Svc["Service Layer"]
    Svc --> Mapper1["CourseMapper.toEntity()"]
    Mapper1 --> Ent["Course @Entity -> DB"]
    Ent --> Mapper2["CourseMapper.toResponse()"]
    Mapper2 --> ResDTO["CourseResponse DTO -> Client JSON"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** استخدام DTO واحد للـ Request والـ Response (مثلاً `UserDTO` فيه `password` و`id` مع بعض)، أو وضع `@Repository` جوه الـ `Controller` مباشرة (كسر الـ Separation of Concerns).
- **اللي الانترفيور بيختبره:** فهمك للـ Layered Architecture وحماية الـ Domain Model.

### 6. Source
- [[11-DTO Pattern]]
- [[5-mapstruct]]
- [[1-N1]]
- [[FLOW]]

---

## Q4 (Medium): Bean Validation (`@Valid` vs `@Validated`) & Nested Validation

> [!question] Interview Question
> **In `LessonController`, when should you use `@Valid` vs `@Validated`? What different exceptions do they throw, and how do you validate a nested object (like `Address` inside `UserRequest`) or path/query parameters?**

### 1. Short Answer
**`@Valid`** (Jakarta Bean Validation) is used on `@RequestBody` DTOs and on nested object fields to trigger recursive validation, throwing **`MethodArgumentNotValidException`**. **`@Validated`** (Spring annotation) is placed at the class level on a Controller or Service to enable AOP method-level validation on **`@PathVariable`**, **`@RequestParam`**, and **`@RequestHeader`**, throwing **`ConstraintViolationException`**.

### 2. Detailed Explanation
الفرق ده بيتسأل كتير جداً في الانترفيو وبيعمل لخبطة عند ناس كتير:
1. لو عايز تتأكد إن الـ JSON اللي جاي في `@RequestBody` سليم (`@NotBlank`, `@Email`, `@Pattern`)، بتحط `@Valid` جنب `@RequestBody`.
   - لو فيه field جوه الـ DTO عبارة عن object تاني (مثلاً `Address` جوه `CourseRequest`)، **لازم تحط `@Valid` فوق field الـ `Address` نفسه** وإلا Spring مش هيدخل يتحقق من `street` و`city`!
2. لو عايز تتحقق من `@PathVariable @Positive Long courseId` أو `@RequestParam @Min(0) int page`، الـ `@Valid` لوحده **مش هيشتغل**! لازم تحط **`@Validated`** فوق الكلاس (`LessonController`) عشان Spring يعمل AOP Proxy يتحقق من الباراميترات قبل ما الميثود تدخل.

| Annotation | المكان | بيتحقق من إيه؟ | الـ Exception اللي بيترمي |
|---|---|---|---|
| `@Valid` | جنب `@RequestBody` أو فوق Nested field | الـ fields اللي جوه الـ DTO | `MethodArgumentNotValidException` |
| `@Validated` | فوق الكلاس (`@RestController` / `@Service`) | `@PathVariable`, `@RequestParam`, Validation Groups | `ConstraintViolationException` |

### 3. Code Example

```java
@RestController
@RequestMapping("/api/v1/courses/{courseId}/lessons")
@Validated // Enables validation on @PathVariable and @RequestParam!
@RequiredArgsConstructor
public class LessonController {

    @GetMapping
    public ResponseEntity<ApiResponse<PaginationResponse<LessonResponse>>> getLessonsInSection(
            @PathVariable @Positive(message = "Course ID must be positive") Long courseId,
            @RequestParam(defaultValue = "0") @Min(0) int page) {
        // Throws ConstraintViolationException if courseId <= 0 or page < 0
        return ResponseEntity.ok(/* ... */ null);
    }

    @PostMapping
    public ResponseEntity<ApiResponse<LessonResponse>> createLesson(
            @PathVariable @Positive Long courseId,
            @Valid @RequestBody LessonRequest request) { // Throws MethodArgumentNotValidException if DTO invalid
        return ResponseEntity.status(HttpStatus.CREATED).body(/* ... */ null);
    }
}
```

### 4. Diagram

```mermaid
flowchart TD
    Req["Incoming Request"] --> PathCheck{"@Validated on Controller?"}
    PathCheck -- "Invalid @PathVariable / @RequestParam" --> CVE["ConstraintViolationException -> 400"]
    PathCheck -- "Valid" --> BodyCheck{"@Valid on @RequestBody?"}
    BodyCheck -- "Invalid DTO / Nested @Valid" --> MANVE["MethodArgumentNotValidException -> 400"]
    BodyCheck -- "Valid" --> Exec["Controller Method Executes"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** نسيان `@NotBlank` vs `@NotEmpty` vs `@NotNull` (`"   "` بتعدي من `@NotNull` و`@NotEmpty` لكن `@NotBlank` بترفضها)، أو نسيان `@Valid` على Nested Objects.
- **اللي الانترفيور بيختبره:** هل بتعالج الـ 2 Exceptions (`MethodArgumentNotValidException` و`ConstraintViolationException`) في `GlobalExceptionHandler`؟ → Leads to [[#Q5 (Medium-Hard): Global Exception Handling (@RestControllerAdvice)]].

### 6. Source
- [[16-Validation framework]]
- [[6-@Validated]]
- [[4-recap]]

---

## Q5 (Medium-Hard): Global Exception Handling (`@RestControllerAdvice`)

> [!question] Interview Question
> **You want to remove all `try/catch` blocks from your Controllers and return clean, consistent JSON errors (400 for validation, 404 for missing `Author`/`Course`, 409 for duplicate email, 500 for unexpected errors). How do you design `GlobalExceptionHandler` using `@RestControllerAdvice`?**

### 1. Short Answer
You create a class annotated with `@RestControllerAdvice` (`@ControllerAdvice + @ResponseBody`) containing `@ExceptionHandler` methods for each exception type (`ResourceNotFoundException` -> 404, `DuplicateResourceException` -> 409, `MethodArgumentNotValidException` -> 400 with field-level map, and a fallback `Exception.class` -> 500). Spring intercepts exceptions thrown from any Controller/Service and routes them to the most specific handler, returning `ResponseEntity<ApiErrorResponse>`.

### 2. Detailed Explanation
بدل ما تكتب `try/catch` في كل ميثود في كل Controller، بنجمع كل معالجة الأخطاء في مكان واحد (**Cross-Cutting Concern**):
1. **Custom Business Exceptions** (كلها `extends RuntimeException` عشان تعمل Rollback في `@Transactional` تلقائياً): مثل `ResourceNotFoundException` (404)، `DuplicateResourceException` (409)، `BadRequestException` (400)، `UnauthorizedException` (403).
2. **Validation Errors**: تمسك `MethodArgumentNotValidException` وتلف على `ex.getBindingResult().getFieldErrors()` وترجع Map بالـ field والرسالة.
3. **Fallback Handler (`Exception.class`)**: مهم جداً للأمان! بيمسك أي خطأ غير متوقع (زي DB connection drop) ويرجع `500 Internal Server Error` برسالة عامة زي `"Something went wrong"` من غير ما يسرب الـ StackTrace أو أسماء الجداول لليوزر!

### 3. Code Example

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ApiResponse<Void>> handleNotFound(ResourceNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
                .body(ApiResponse.error(ex.getMessage(), 404));
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ApiResponse<Map<String, String>>> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors()
                .forEach(err -> errors.put(err.getField(), err.getDefaultMessage()));
        return ResponseEntity.badRequest()
                .body(ApiResponse.error("Validation failed", errors, 400));
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiResponse<Void>> handleAll(Exception ex) {
        // Log ex internally, never leak stack trace to client!
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body(ApiResponse.error("Internal server error", 500));
    }
}
```

### 4. Diagram

```mermaid
flowchart LR
    Svc["Service throws ResourceNotFoundException"] --> Ctrl["Controller (no try/catch)"]
    Ctrl --> DS["DispatcherServlet"]
    DS --> GEH["@RestControllerAdvice (GlobalExceptionHandler)"]
    GEH -- "Matches @ExceptionHandler" --> Res["404 JSON ApiResponse"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** نسيان إرجاع رسالة عامة في `handleAll(Exception.class)` وإرجاع `ex.getMessage()` (اللي ممكن يحتوي على SQL query أو تفاصيل داخلية!).
- **اللي الانترفيور بيختبره:** هل بتعرف تصمم Error Handling مركزي وآمن، وهل فاهم إن `@RestControllerAdvice` بيمسك أخطاء الـ MVC فقط مش أخطاء الـ Security Filters؟

### 6. Source
- [[17-Global Exception Handling]]
- [[1-EXP]]
- [[4-recap]]

---

## Q6 (Medium): HTTP Methods, Idempotency & `PUT` vs `PATCH`

> [!info] Not in your notes: added to complete the topic
> تفاصيل الـ Idempotency والفرق العملي بين `PUT` و`PATCH` مضافة لاستكمال أسئلة الـ REST API الشائعة. راجع [[99_Gaps_And_Additions#10. REST Idempotency & PUT vs PATCH]].

> [!question] Interview Question
> **Which HTTP methods are Safe and which are Idempotent? Explain the difference between `PUT` and `PATCH` when updating a `Course`, and what happens if a client retries a `POST` request due to network timeout.**

### 1. Short Answer
**Safe** methods (`GET`, `HEAD`) don't modify server state. **Idempotent** methods (`GET`, `PUT`, `DELETE`) produce the same server state whether called once or 10 times. `PUT` replaces the **entire** resource (missing fields become `null`/default), while `PATCH` performs a **partial** update (e.g., changing only `CourseStatus` to `PUBLISHED`). `POST` is **not** idempotent, so retrying a timed-out `POST /enroll` or payment request can create duplicates unless guarded by unique constraints or an Idempotency Key.

### 2. Detailed Explanation

| Method | Safe? | Idempotent? | Use Case in SkillHub |
|---|---|---|---|
| `GET` | Yes | Yes | جلب كورسات (`GET /api/v1/courses`) |
| `POST` | No | **No** | إنشاء كورس أو تسجيل طالب (`POST /enroll`) — التكرار يعمل Duplicate! |
| `PUT` | No | Yes | تحديث الكورس بالكامل (`PUT /courses/{id}`) |
| `PATCH` | No | Technically No (often made idempotent) | نشر الكورس فقط (`PATCH /courses/{id}/publish`) |
| `DELETE` | No | Yes | حذف كورس (`DELETE /courses/{id}`) |

### 3. Code Example

```java
// PUT: Full replacement DTO (all required fields)
@PutMapping("/{id}")
public ResponseEntity<ApiResponse<CourseResponse>> updateCourse(
        @PathVariable Long id, @Valid @RequestBody UpdateCourseRequest request) { ... }

// PATCH: Partial state transition (e.g., DRAFT -> PUBLISHED)
@PatchMapping("/{id}/publish")
public ResponseEntity<ApiResponse<CourseResponse>> publishCourse(@PathVariable Long id) { ... }
```

### 4. Diagram

```mermaid
flowchart LR
    Retry["Client retries timed-out request"] --> Check{"HTTP Method?"}
    Check -- "PUT /courses/5" --> Same["Same final state (Idempotent)"]
    Check -- "POST /enroll" --> Dup["Risk of Duplicate Enrollment! Needs Unique Constraint / Idempotency Key"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** استخدام `PUT` لتعديل حقل واحد بس (زي تغيير status)، أو نسيان حماية `POST` من الـ double-click / network retries.
- **اللي الانترفيور بيختبره:** ربطك بين HTTP semantics وDatabase constraints (زي `existsByStudentIdAndCourseId` + `@UniqueConstraint` في ملاحظاتك).

### 6. Source
- [[2-Course Feature]]
- [[2-Unique Constraint]]
- [[99_Gaps_And_Additions#10. REST Idempotency & PUT vs PATCH]]
