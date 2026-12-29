# 05 — Spring Security, Filter Chain, RBAC & Stateless JWT

> [!tip] إزاي تذاكر الملف ده؟
> الملف ده بيغطي رحلة الأمان كاملة من `SecurityFilterChain` و`AuthenticationManager` لحد `JwtAuthFilter` و`@PreAuthorize` و`AuthenticationEntryPoint`، بأمثلة `SkillHub` (`Courses_Pilot`) وملاحظات `Spring Security`.

---

## Q1 (Easy): Authentication vs Authorization, `Principal`, & `Role` vs `Privilege` (RBAC)

> [!question] Interview Question
> **Explain the difference between Authentication and Authorization in Spring Security. What is a `Principal`, and how does Spring Security distinguish between a `Role` and an `Authority`/`Privilege`?**

### 1. Short Answer
**Authentication** verifies *who you are* (login via password/JWT -> 401 if invalid), while **Authorization** verifies *what you are allowed to do* (permissions -> 403 if denied). A **`Principal`** is the currently authenticated user stored in `SecurityContextHolder`. In Spring Security, both roles and privileges are represented as `GrantedAuthority` strings, where by convention a **`Role`** is prefixed with **`ROLE_`** (e.g., `ROLE_INSTRUCTOR`, matched by `hasRole("INSTRUCTOR")`), whereas a fine-grained **`Privilege`** has no prefix (e.g., `COURSE_PUBLISH`, matched by `hasAuthority("COURSE_PUBLISH")`).

### 2. Detailed Explanation
التشبيه اللي في ملاحظاتك:
- **Authentication**: الباسبور في المطار — بيتأكد إنك أنت فعلاً "علي".
- **Authorization**: تذكرة السفر — هل مسموحلك تدخل درجة رجال الأعمال ولا الاقتصادية؟

في Spring Security:
- لما تكتب `hasRole("ADMIN")`, Spring أوتوماتيك بيدور على `GrantedAuthority` اسمها `"ROLE_ADMIN"`.
- لو كتبت `hasAuthority("ROLE_ADMIN")` أو `hasAuthority("COURSE_CREATE")`, بيدور على النص زي ما هو بالظبط.
- الـ **RBAC (Role-Based Access Control)** في مشروع `SkillHub`: عندنا `Role` enum فيه `STUDENT`, `INSTRUCTOR`, `ADMIN`، وبنرجع في `User.getAuthorities()` قائمة فيها `new SimpleGrantedAuthority("ROLE_" + role.name())`.

### 3. Code Example

```java
// Inside User entity implementing UserDetails
@Override
public Collection<? extends GrantedAuthority> getAuthorities() {
    // Prefix with ROLE_ so @PreAuthorize("hasRole('INSTRUCTOR')") works!
    return List.of(new SimpleGrantedAuthority("ROLE_" + role.name()));
}
```

### 4. Diagram

```mermaid
flowchart LR
    Req["HTTP Request"] --> AuthN["Authentication: Who are you? (401 if fails)"]
    AuthN --> AuthZ["Authorization: Are you allowed? (403 if fails)"]
    AuthZ --> Ctrl["Controller / Service"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** إن `getAuthorities()` ترجع `"ADMIN"` من غير `"ROLE_"` وبعدين تستخدم `hasRole("ADMIN")` — ساعتها هيرفض الدخول ويرجع `403 Forbidden`!
- **اللي الانترفيور بيختبره:** فهمك للفرق الدقيق بين `hasRole()` و`hasAuthority()` والفرق بين `401` و`403`.

### 6. Source
- [[2-ITI Security]]
- [[2-spring/05-spring-security/roadmap-notes/3-]]
- [[user entity]]

---

## Q2 (Medium): Spring Security Architecture (`SecurityFilterChain`, `AuthenticationManager`, `AuthenticationProvider`, `SecurityContextHolder`)

> [!question] Interview Question
> **Walk me through what happens internally when a user sends `POST /api/v1/auth/login` with email and password. How do `SecurityFilterChain`, `AuthenticationManager`, `AuthenticationProvider`, `UserDetailsService`, `PasswordEncoder`, and `SecurityContextHolder` interact?**

### 1. Short Answer
Incoming requests are intercepted by Spring Security's **`SecurityFilterChain`** (via `DelegatingFilterProxy` -> `FilterChainProxy`). On login, `AuthService` creates a `UsernamePasswordAuthenticationToken` and passes it to **`AuthenticationManager`** (`ProviderManager`), which delegates to **`DaoAuthenticationProvider`**. That provider loads the user via **`UserDetailsService.loadUserByUsername()`**, verifies the password with **`PasswordEncoder` (BCrypt)**, and returns an authenticated `Authentication` object that gets stored in **`SecurityContextHolder`** (ThreadLocal) and used to generate the JWT.

### 2. Detailed Explanation
التشبيه الإداري اللي في ملاحظاتك:
- **`AuthenticationManager`**: المدير — يستقبل طلب التحقق ويوجهه للموظف المناسب.
- **`AuthenticationProvider`** (`DaoAuthenticationProvider`): الموظف اللي بينفذ التحقق فعلاً:
  1. ينادي `CustomUserDetailsService.loadUserByUsername(email)` يجيب اليوزر من الـ DB.
  2. يستخدم `BCryptPasswordEncoder.matches(rawPassword, encodedPassword)` يقارن الباسورد.
  3. يتأكد إن الحساب مش مقفول أو معطل (`isEnabled()`).
- **`SecurityContextHolder`**: الخزنة المؤقتة (على مستوى الـ **Thread** الحالي باستخدام `ThreadLocal`) اللي بتحفظ الـ `Authentication` object طول مدة الـ Request.

> [!warning] ملاحظة مهمة في Stateless JWT
> بما إن الـ API بتاعنا **Stateless** (`SessionCreationPolicy.STATELESS`), الـ `SecurityContextHolder` **بيتمسح أوتوماتيك** بعد ما الـ Request يخلص ويرجع الـ Response! عشان كده في كل Request جديد، الـ `JwtAuthFilter` لازم يقرأ التوكن ويملى الـ `SecurityContextHolder` من تاني.

### 3. Code Example

```java
// Inside AuthServiceImpl.login()
public AuthResponse login(LoginRequest request) {
    // 1. Triggers AuthenticationManager -> DaoAuthenticationProvider -> UserDetailsService + BCrypt
    Authentication auth = authenticationManager.authenticate(
            new UsernamePasswordAuthenticationToken(request.email(), request.password())
    );
    // 2. If valid, generate JWT for the authenticated UserDetails
    User user = (User) auth.getPrincipal();
    String token = jwtService.generateToken(user);
    return new AuthResponse(token);
}
```

### 4. Diagram

```mermaid
sequenceDiagram
    participant C as AuthService
    participant AM as AuthenticationManager
    participant AP as DaoAuthenticationProvider
    participant UDS as CustomUserDetailsService
    participant PE as BCryptPasswordEncoder

    C->>AM: authenticate(email, rawPassword)
    AM->>AP: delegate
    AP->>UDS: loadUserByUsername(email)
    UDS-->>AP: UserDetails (with hashed password)
    AP->>PE: matches(rawPassword, hashedPassword)
    PE-->>AP: true
    AP-->>C: Authenticated Authentication Object
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** تخزين الباسورد Plaintext أو مقارنة الباسورد بـ `.equals()` بدل `PasswordEncoder.matches()` (BCrypt بيستخدم random salt كل مرة، فمفيش اتنين hash شبه بعض حتى لنفس الباسورد!).
- **اللي الانترفيور بيختبره:** معرفتك بتدفق المكونات الأساسية جوه Spring Security.

### 6. Source
- [[0-FLOW]]
- [[2.1-Authentication Manager]]
- [[2.2-Authentication Provider]]
- [[2.3-Security Context]]
- [[8-All Before JWT]]

---

## Q3 (Medium): `UserDetails`, `UserDetailsService` vs `UserDetailsManager` & `CompromisedPasswordChecker`

> [!question] Interview Question
> **Why must your `User` entity (or a wrapper) implement `UserDetails`? What is the difference between `UserDetailsService` and `UserDetailsManager`, and how does `CompromisedPasswordChecker` improve registration security?**

### 1. Short Answer
Spring Security is generic and doesn't know your database `User` table structure, so **`UserDetails`** acts as the standard contract (`getUsername()`, `getPassword()`, `getAuthorities()`, `isEnabled()`). **`UserDetailsService`** is a read-only interface with one method (`loadUserByUsername`) used during authentication, whereas **`UserDetailsManager`** extends it with CRUD operations (`createUser`, `updateUser`, `changePassword`). **`CompromisedPasswordChecker`** (`HaveIBeenPwnedRestApiPasswordChecker`) checks if a chosen password has appeared in known data breaches.

### 2. Detailed Explanation
- لو عندك `User` Entity في PostgreSQL، Spring Security ميعرفش اسم عمود الباسورد ولا الإيميل. لما `User implements UserDetails` (أو تعمل `CustomUserDetails` wrapper لفصل الـ Domain عن Security)، Spring بيعرف يتعامل معاه مباشرة.
- **`UserDetailsService` vs `UserDetailsManager`**: في المشاريع الحقيقية بنستخدم `UserDetailsService` للـ Login فقط، وبنعمل عمليات التسجيل وتغيير الباسورد في `AuthService` / `UserService` عشان نتحكم في DTOs والـ Validation والـ Business Rules.
- **`CompromisedPasswordChecker`** (ميزة حديثة في Spring Security 6.3+): بتفحص الباسورد وقت التسجيل ضد قواعد بيانات التسريبات العالمية من غير ما تبعت الباسورد نفسه!

### 3. Code Example

```java
@Service
@RequiredArgsConstructor
public class CustomUserDetailsService implements UserDetailsService {

    private final UserRepository userRepository;

    @Override
    public UserDetails loadUserByUsername(String email) throws UsernameNotFoundException {
        return userRepository.findByEmail(email)
                .orElseThrow(() -> new UsernameNotFoundException("User not found: " + email));
    }
}
```

### 4. Diagram

```mermaid
classDiagram
    class UserDetails {
        <<interface>>
        +getUsername()
        +getPassword()
        +getAuthorities()
        +isEnabled()
    }
    class UserDetailsService {
        <<interface>>
        +loadUserByUsername(username)
    }
    class UserDetailsManager {
        <<interface>>
        +createUser(user)
        +changePassword(old, new)
    }
    UserDetailsService <|-- UserDetailsManager
    UserDetails <|.. User
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** إن `isEnabled()` أو `isAccountNonLocked()` يرجعوا `false` بالخطأ (أو نسيان قيمتهم الافتراضية في `@Builder` من غير `@Builder.Default`!)، فكل المستخدمين يترفض دخولهم بـ `DisabledException`.
- **اللي الانترفيور بيختبره:** تفاصيل تطبيق `UserDetails` و`UserDetailsService` عملياً.

### 6. Source
- [[7-UserDetails Interface]]
- [[3.2-UserDetailsService Bean]]
- [[3.3-Compromised Password Checker]]
- [[3.4-UserDetailsService vs UserDetailsManager]]

---

## Q4 (Medium-Hard): Stateless JWT Flow (`JwtService`, `SigningKey`, `JwtAuthFilter extends OncePerRequestFilter`)

> [!question] Interview Question
> **Explain the 3 parts of a JWT and the role of the `SigningKey`. Walk through every step inside `JwtAuthFilter` (extending `OncePerRequestFilter`) when an authenticated request arrives.**

### 1. Short Answer
A JWT consists of **Header** (algorithm), **Payload** (claims like `sub`, `iat`, `exp`, roles), and **Signature** (HMAC-SHA256 hash using a secret `SigningKey` to prevent tampering). `JwtAuthFilter` extends `OncePerRequestFilter` so it executes once per request: it reads the `Authorization: Bearer <token>` header, extracts the username, checks that `SecurityContextHolder.getContext().getAuthentication() == null`, loads `UserDetails`, validates the token (`isTokenValid`), sets the `UsernamePasswordAuthenticationToken` in `SecurityContextHolder`, and calls `filterChain.doFilter()`.

### 2. Detailed Explanation
ليه بنورث من **`OncePerRequestFilter`**؟ عشان نضمن إن الفلتر يتنفذ **مرة واحدة فقط** لكل HTTP Request حتى لو حصل internal forward جوه Spring MVC.

**خطوات `JwtAuthFilter` بالترتيب (من ملاحظاتك في `3.7.4-HwtSecurityFilter.md`):**
1. اقرأ `Authorization` Header. لو فاضي أو مش بيبدأ بـ `"Bearer "` → سيب الـ Request يكمل (`filterChain.doFilter`) عشان لو كان Public Endpoint (`/auth/login`) يعدي، ولو Protected هيقف قدام عند `AuthorizationFilter`.
2. قص `"Bearer "` (`substring(7)`) واستخرج الـ `userEmail` من الـ Token (`extractUsername`).
3. اتأكد إن `userEmail != null` وإن `SecurityContextHolder.getContext().getAuthentication() == null`.
4. حمل `UserDetails` من الداتابيز (أو من Claims لو مش محتاج DB hit).
5. تحقق بـ `jwtService.isTokenValid(jwt, userDetails)` (إن التوكن يخص نفس اليوزر + مش منتهي الصلاحية `isTokenExpired`).
6. اعمل `UsernamePasswordAuthenticationToken` (مع `authorities` و`WebAuthenticationDetailsSource`) وحطه في `SecurityContextHolder`.

> [!warning] تحذير أمني مهم
> التوكن الـ JWT **مش مشفر** (الـ Header والـ Payload مجرد Base64Url — أي حد يقدر يقرأهم!). الـ **Signature** هي اللي بتمنع التعديل فيه. عشان كده **ممنوع** تحط الباسورد أو بيانات حساسة جوه الـ Payload، والـ `SigningKey` لازم يكون على الأقل 256-bit ومخفي في Environment Variable (`${JWT_SECRET}`).

### 3. Code Example

```java
@Component
@RequiredArgsConstructor
public class JwtAuthFilter extends OncePerRequestFilter {

    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        String authHeader = request.getHeader("Authorization");
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        String jwt = authHeader.substring(7);
        String userEmail = jwtService.extractUsername(jwt);

        if (userEmail != null && SecurityContextHolder.getContext().getAuthentication() == null) {
            UserDetails userDetails = userDetailsService.loadUserByUsername(userEmail);
            if (jwtService.isTokenValid(jwt, userDetails)) {
                UsernamePasswordAuthenticationToken authToken = new UsernamePasswordAuthenticationToken(
                        userDetails, null, userDetails.getAuthorities());
                authToken.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        }
        filterChain.doFilter(request, response);
    }
}
```

### 4. Diagram

```mermaid
sequenceDiagram
    participant C as Client (Bearer JWT)
    participant F as JwtAuthFilter
    participant JS as JwtService
    participant UDS as UserDetailsService
    participant SC as SecurityContextHolder

    C->>F: Request with Authorization: Bearer xxx
    F->>JS: extractUsername(jwt)
    JS-->>F: ali@example.com
    F->>UDS: loadUserByUsername("ali@example.com")
    UDS-->>F: UserDetails
    F->>JS: isTokenValid(jwt, userDetails)
    JS-->>F: true (signature valid & not expired)
    F->>SC: setAuthentication(authToken)
    F->>C: filterChain.doFilter() -> Controller
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** نسيان استدعاء `filterChain.doFilter(request, response)` في نهاية الفلتر (الـ Request هيتوقف ومش هيوصل للـ Controller أبداً!)، أو رمي `RuntimeException` جوه الفلتر من غير ما تعالجه.
- **اللي الانترفيور بيختبره:** فهمك الدقيق لكل سطر في `JwtAuthFilter` والفرق بين Encoding (Base64) وSigning (HMAC) وEncryption.

### 6. Source
- [[3.6-JWT]]
- [[3.7-SigningKey]]
- [[3.7.1-Generate Token]]
- [[3.7.2-Extract Claims]]
- [[3.7.3-IsTokenValid]]
- [[3.7.4-HwtSecurityFilter]]

---

## Q5 (Medium-Hard): URL-level `requestMatchers` vs `@PreAuthorize` & Resource Ownership

> [!question] Interview Question
> **In `SkillHub`, URL-level security allows any `INSTRUCTOR` to call `PUT /api/v1/courses/5`. How do you prevent Instructor B from editing or deleting Instructor A's course? Also, how do you get the current user in a Controller without coupling your Service layer to `SecurityContextHolder`?**

### 1. Short Answer
URL-level `requestMatchers` and `@PreAuthorize("hasRole('INSTRUCTOR')")` only check **role membership**, not **resource ownership**. You must enforce ownership in the **Service layer** (e.g., checking `course.getInstructor().getEmail().equals(currentUserEmail)` and throwing `AccessDeniedException` / `UnauthorizedException` if mismatched). To keep the Service decoupled and easy to unit-test, extract the user via `Authentication` or `@AuthenticationPrincipal` in the Controller and pass `email` / `userId` as a plain parameter to the Service.

### 2. Detailed Explanation
السيناريو ده بيفرق بين المبرمج المبتدئ والـ Senior:
- `SecurityConfig` (`requestMatchers(PUT, "/api/v1/courses/**").hasRole("INSTRUCTOR")`) بتتأكد بس إن اللي باعت الطلب معاه رول `INSTRUCTOR`.
- لكن هل Instructor B يملك كورس رقم 5 بتاع Instructor A؟ SecurityConfig متعرفش! ده **Business-level Authorization (Ownership Check)** بيتعمل جوه `CourseServiceImpl`.
- **ليه بنبعت `email` أو `userId` للـ Service بدل ما نستخدم `SecurityContextHolder` جوه الـ Service؟** عشان في الـ Unit Test تقدر تنادي `courseService.deleteCourse(5L, "ali@example.com")` مباشرة من غير ما تضطر تعمل Mock لـ `SecurityContextHolder`!

### 3. Code Example

```java
// Controller: extracts principal cleanly and passes email to Service
@DeleteMapping("/{id}")
@PreAuthorize("hasAnyRole('INSTRUCTOR', 'ADMIN')") // Requires @EnableMethodSecurity on SecurityConfig!
public ResponseEntity<ApiResponse<Void>> deleteCourse(
        @PathVariable Long id,
        Authentication authentication) {
    courseService.deleteCourse(id, authentication.getName());
    return ResponseEntity.noContent().build();
}

// Service: enforces ownership cleanly (easy to unit test!)
public void deleteCourse(Long courseId, String userEmail) {
    Course course = courseRepository.findById(courseId)
            .orElseThrow(() -> new ResourceNotFoundException("Course not found"));
    if (!course.getInstructor().getEmail().equals(userEmail)) {
        throw new UnauthorizedException("You do not own this course"); // 403
    }
    courseRepository.delete(course);
}
```

### 4. Diagram

```mermaid
flowchart TD
    Req["DELETE /api/v1/courses/5"] --> Filter["1. SecurityFilterChain: Valid JWT?"]
    Filter --> PreAuth["2. @PreAuthorize: Has INSTRUCTOR or ADMIN role?"]
    PreAuth --> Service["3. Service Ownership Check: course.instructor == currentUser?"]
    Service -- "No" --> Denied["403 Forbidden (UnauthorizedException)"]
    Service -- "Yes" --> Delete["Delete Course"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** نسيان وضع **`@EnableMethodSecurity`** على `SecurityConfig` (من غيرها `@PreAuthorize` بيتجاهل تماماً وبيعدي أي حد!).
- **اللي الانترفيور بيختبره:** الوعي بثغرات **IDOR (Insecure Direct Object Reference)** وفصل الـ `SecurityContext` عن الـ Service layer.

### 6. Source
- [[11-@PreAuthorized]]
- [[12-# Authentication Parameter في Spring Security]]
- [[z-permissions]]
- [[3.1.1-Request Matcher]]

---

## Q6 (Hard): `AuthenticationEntryPoint` (401) vs `AccessDeniedHandler` (403)

> [!question] Interview Question
> **Why doesn't your `@RestControllerAdvice` (`GlobalExceptionHandler`) catch `AuthenticationException` or `JwtException` thrown inside `JwtAuthFilter`? How do `AuthenticationEntryPoint` and `AccessDeniedHandler` solve this?**

### 1. Short Answer
`@RestControllerAdvice` only catches exceptions thrown inside `DispatcherServlet` (Controllers/Services). Security filters run **before** `DispatcherServlet`, so Spring Security uses **`AuthenticationEntryPoint`** (returns `401 Unauthorized` when an unauthenticated user hits a protected endpoint) and **`AccessDeniedHandler`** (returns `403 Forbidden` when an authenticated user lacks the required role). You configure both in `SecurityFilterChain.exceptionHandling(...)` to write clean JSON `ApiResponse` bodies.

### 2. Detailed Explanation
مشكلة شهيرة: اليوزر يبعت Request من غير Token أو بـ Token بايظ، وبدل ما يرجع JSON منسق، Spring يرجع صفحة بيضاء فاضية `403` أو `401`!
ليه `@RestControllerAdvice` ممسكش الخطأ؟ لأن الـ **Filter Chain** شغال **قبل** ما `DispatcherServlet` يستلم الطلب أصلاً.

| Interface | إمتى يشتغل؟ | HTTP Status |
|---|---|---|
| **`AuthenticationEntryPoint`** | المستخدم **غير مسجل دخول** (مفيش Token أو Token غلط) وحاول يدخل endpoint محمي | `401 Unauthorized` |
| **`AccessDeniedHandler`** | المستخدم **مسجل دخول** (Token سليم) بس معندوش الـ **Role** المطلوب (مثلاً `STUDENT` بيحاول ينادي endpoint `ADMIN`) | `403 Forbidden` |

### 3. Code Example

```java
@Component
public class CustomAuthEntryPoint implements AuthenticationEntryPoint {
    @Override
    public void commence(HttpServletRequest request, HttpServletResponse response,
                         AuthenticationException authException) throws IOException {
        response.setStatus(HttpServletResponse.SC_UNAUTHORIZED); // 401
        response.setContentType("application/json");
        response.getWriter().write("{\"success\":false,\"message\":\"Unauthorized: "
                + authException.getMessage() + "\"}");
    }
}
```

### 4. Diagram

```mermaid
flowchart TD
    Req["Request enters SecurityFilterChain"] --> Auth{"Authenticated?"}
    Auth -- "No" --> AEP["AuthenticationEntryPoint -> 401 JSON"]
    Auth -- "Yes" --> Role{"Has required Role?"}
    Role -- "No" --> ADH["AccessDeniedHandler -> 403 JSON"]
    Role -- "Yes" --> DS["DispatcherServlet -> Controller -> @RestControllerAdvice"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** الخلط بين `401` (مين أنت؟) و`403` (أنا عارفك بس مش مسموحلك)، أو محاولة مسك أخطاء الفلتر بـ `@RestControllerAdvice` من غير ربط `HandlerExceptionResolver`.
- **اللي الانترفيور بيختبره:** فهم حدود الـ Filter Chain vs Spring MVC.

### 6. Source
- [[113-AuthenticationEntryPoint interface in Spring Security]]
- [[6-Security Config Basics]]
- [[99_Gaps_And_Additions#7. AccessDeniedHandler vs AuthenticationEntryPoint & CORS]]

---

## Q7 (Medium): CSRF Attacks, Why Stateless JWT Disables CSRF & CORS

> [!question] Interview Question
> **What is a CSRF attack, and why is it safe to disable CSRF (`csrf.disable()`) in a Stateless JWT REST API, whereas you MUST keep it enabled in a traditional cookie/session web app?**

### 1. Short Answer
**CSRF (Cross-Site Request Forgery)** tricks a logged-in user's browser into sending an unwanted request to a trusted site (e.g., bank transfer) because the browser **automatically attaches session cookies** to every request. In a **Stateless JWT API** where tokens are sent manually in the `Authorization: Bearer` header (not cookies), malicious sites cannot read or attach that header, so CSRF is not a threat and `csrf.disable()` is safe.

### 2. Detailed Explanation
تخيل إنك فاتح موقع البنك في Tab (ومعاه `JSESSIONID` cookie في المتصفح)، ودخلت في Tab تانية على موقع هاكر فيه فورم مخفي بيعمل `POST` لموقع البنك:
- المتصفح هيبعت الـ `JSESSIONID` cookie **تلقائياً** مع الطلب، والبنك هيفتكر إنك أنت اللي بعته!
- **الحل مع Sessions**: الـ **CSRF Token** (اللي الموقع الخبيث ميقدرش يقرأه بسبب Same-Origin Policy).
- **مع Stateless JWT في `Authorization` Header**: المتصفح مش بيبعت الـ `Authorization` header لوحده من موقع تاني، فلازم الـ JavaScript بتاعك هو اللي يحطه. لكن لو حطيت الـ JWT نفسه جوه `HttpOnly` Cookie، يبقى لازم تفعل CSRF تاني!

### 3. Code Example

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    return http
            .csrf(AbstractHttpConfigurer::disable) // Safe ONLY because we use Stateless Bearer JWT, not cookies!
            .sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/api/v1/auth/**").permitAll()
                    .anyRequest().authenticated())
            .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
            .build();
}
```

### 4. Diagram

```mermaid
flowchart LR
    subgraph CookieAuth["Cookie-Based Session (CSRF Vulnerable)"]
        Evil1["Evil Site"] -- "Auto-sends JSESSIONID Cookie" --> Bank["Bank API (Needs CSRF Token)"]
    end
    subgraph JwtAuth["Stateless Bearer JWT (CSRF Safe)"]
        Evil2["Evil Site"] -- "Cannot attach Authorization: Bearer Header" --> API["REST API (401 Rejected)"]
    end
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** تعطيل CSRF من غير تفكير حتى لو التطبيق بيستخدم Session Cookies!
- **اللي الانترفيور بيختبره:** فهم سبب وجود CSRF وإمتى يتقفل وإمتى يتساب.

### 6. Source
- [[4-CSRF]]
- [[5-CSRF TOKEN]]
- [[6-Security Config Basics]]

---

## Q8 (Hard): JWT Revocation (Logout) & Refresh Token Rotation

> [!info] Not in your notes: added to complete the topic
> موضوع إبطال الـ JWT عند الـ Logout والـ Refresh Token مضاف لاستكمال أسئلة الـ JWT المتقدمة. راجع [[99_Gaps_And_Additions#8. JWT Revocation, Refresh Tokens & OAuth2]].

> [!question] Interview Question
> **A user clicks "Logout" or their account is compromised, but their Stateless JWT still has 20 hours left before expiration. How do you invalidate a stateless JWT immediately, and why do production systems pair short-lived Access Tokens with Refresh Tokens?**

### 1. Short Answer
Because a stateless JWT is self-contained and valid until `exp`, you cannot "delete" it from the client alone. To support immediate logout/revocation, you use **short-lived Access Tokens** (e.g., 15 minutes) paired with **Refresh Tokens** (stored in DB/Redis) that can be revoked, and/or maintain a **Redis JWT Blacklist** (storing the token's `jti` with a TTL equal to its remaining lifetime) checked inside `JwtAuthFilter`.

### 2. Detailed Explanation
في الـ Production، مينفعش تخلي مدة الـ Access Token يوم كامل (86400000ms) من غير طريقة لإلغائه لو الموظف ساب الشغل أو التوكن اتسرق!
الحل القياسي:
1. **Access Token قصير العمر** (10–15 دقيقة) + **Refresh Token طويل العمر** (7–30 يوم، مخزن في DB أو Redis). لما الـ Access Token يخلص، الـ Frontend بيبعت الـ Refresh Token لـ `/auth/refresh` ياخد Access Token جديد. لو اليوزر عمل Logout، بنمسح الـ Refresh Token من الـ DB/Redis.
2. **Redis Blacklist للـ Logout الفوري**: لما يعمل Logout، بتحط الـ `jti` (Token ID) في Redis مع `TTL` قد الوقت المتبقي في التوكن، و`JwtAuthFilter` يتأكد إنه مش في الـ Blacklist.

### 3. Code Example

```java
// Inside JwtAuthFilter (optional Redis blacklist check)
if (redisTemplate.hasKey("blacklist:" + jwt)) {
    response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
    return;
}
```

### 4. Diagram

```mermaid
sequenceDiagram
    participant C as Client
    participant API as Auth API
    participant R as Redis (Blacklist / Refresh Store)

    C->>API: POST /auth/logout (Access + Refresh Token)
    API->>R: Delete RefreshToken + SET blacklist:jwt TTL=remaining
    C->>API: Next Request with old Access Token
    API->>R: hasKey("blacklist:jwt") -> true!
    API-->>C: 401 Unauthorized
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** إن المرشح يقول "هعمل logout بمسح التوكن من الـ Frontend بس" — لو التوكن اتسرق قبلها، الهكر لسه يقدر يستخدمه!
- **اللي الانترفيور بيختبره:** وعيك بالقيود الأمنية للـ Stateless JWT.

### 6. Source
- [[1-Auth]]
- [[99_Gaps_And_Additions#8. JWT Revocation, Refresh Tokens & OAuth2]]
