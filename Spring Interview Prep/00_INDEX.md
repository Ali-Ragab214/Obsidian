# 🎯 Spring & Java Interview Prep — Master Index

> [!tip] مرحباً بك في بنك أسئلة الانترفيو الخاص بك
> الملف ده مبني بالكامل على ملاحظاتك الشخصية (`Courses_Pilot`, `JAVA CORE☕`, `Spring Core`, `Spring Boot`, `Spring-API`, `Spring Data jpa`, `Spring Security`, `Spring Projects Notes`, `Spring Ai`) ومُكمل بكل المواضيع اللي كانت ناقصة في منهج انترفيو Spring Boot الحقيقي.

---

## 📚 Table of Contents

| # | الملف | التركيز الأساسي | عدد الأسئلة |
|---|---|---|---|
| **01** | [[01_Core_Container_IoC_DI_Beans]] | Coupling, IoC, `ApplicationContext`, DI, Scopes, Circular Deps, Lifecycle, Proxies, Java Core (`record`, `Optional`, `equals/hashCode`) | **9 Questions** |
| **02** | [[02_Spring_Boot_AutoConfig_Starters]] | Starters, Convention over Config, `@SpringBootApplication`, `@Conditional*`, Embedded Servers, `properties`/`yml`, Env Vars, Profiles, Actuator | **7 Questions** |
| **03** | [[03_Spring_MVC_REST]] | Request Lifecycle (`Filter` vs `Interceptor`), `@RestController`, DTOs & MapStruct, `@Valid` vs `@Validated`, `@RestControllerAdvice`, Idempotency | **6 Questions** |
| **04** | [[04_Spring_Data_JPA_Transactions]] | JPA/Hibernate/Spring Data, `EntityManager`, 1st-Level Cache & Dirty Checking, Queries & Pagination, `@MappedSuperclass`, N+1 & `MultipleBagFetchException`, `@Transactional` & Self-Invocation, Propagation/Isolation, Locking, Flyway | **9 Questions** |
| **05** | [[05_Spring_Security_JWT]] | AuthN vs AuthZ, `SecurityFilterChain`, `AuthenticationManager`, `UserDetails`, Stateless JWT & `OncePerRequestFilter`, `@PreAuthorize` & Ownership, `401` vs `403`, CSRF, Revocation & Refresh Tokens | **8 Questions** |
| **06** | [[06_AOP_Caching_Events_Testing]] | Redis Caching (`@Cacheable`/`unless`/`@CacheEvict`), Spring AOP (`@Aspect`/`@Around`), `@Async` & `@TransactionalEventListener`, Testing Pyramid, Spring AI | **5 Questions** |
| **07** | [[07_Cross_Topic_Scenarios]] | **10 سيناريوهات إنتاجية كاملة (End-to-End)** بتربط كل الطبقات مع بعض | **10 Scenarios** |
| **99** | [[99_Gaps_And_Additions]] | شرح مفصل لكل المواضيع اللي كانت ناقصة أو مختصرة في ملاحظاتك (بنفس أسلوبك) | **10 Deep Dives** |

**الإجمالي:** **44 سؤال تحليلي مترابط + 10 سيناريوهات كاملة + 10 مواضيع استكمالية**.

---

## 🗺️ Coverage Matrix (Topic vs Question Number)

| Topic Area | Covered In | Key Original Notes Linked |
|---|---|---|
| **IoC, DI, `ApplicationContext`, Scopes, `@Primary`/`@Qualifier`** | [[01_Core_Container_IoC_DI_Beans]] (Q1–Q6) | [[IOC Container]], [[AplicationContext]], [[Bean & Bean Scope]], [[6-zNote]], [[NOTES]] |
| **Bean Lifecycle & Proxies (JDK vs CGLIB)** | [[01_Core_Container_IoC_DI_Beans]] (Q7–Q8), [[04_Spring_Data_JPA_Transactions]] (Q6) | [[28-Bean Lifecycle]], [[18-Spring proxy]] |
| **Java Core Connected to Spring (`final`, `record`, `Optional`, `equals/hashCode`, Exceptions)** | [[01_Core_Container_IoC_DI_Beans]] (Q3, Q9), [[04_Spring_Data_JPA_Transactions]] (Q6) | [[34-Constructor injection => Immutable]], [[7-records]], [[10-Optional Class]], [[70-HashCode() and equals()]] |
| **Spring Boot, Starters, AutoConfig (`@Conditional*`), Servers, Configs, Profiles, Actuator** | [[02_Spring_Boot_AutoConfig_Starters]] (Q1–Q7), [[99_Gaps_And_Additions]] (1–3) | [[1-What is Spring Boot]], [[2-Auto Configuration Concept]], [[7-Main Class]], [[8-Embeded Server]], [[9-Configs & properties]], [[10-Environment Variables]] |
| **Spring MVC Lifecycle, REST, DTOs, MapStruct, Validation, `@RestControllerAdvice`** | [[03_Spring_MVC_REST]] (Q1–Q6), [[99_Gaps_And_Additions]] (10) | [[🧠 1-رحلة الـ Request داخل Spring MVC + Servlet Container1]], [[11-DTO Pattern]], [[5-mapstruct]], [[6-@Validated]], [[17-Global Exception Handling]] |
| **JPA, `EntityManager`, Dirty Checking, Queries, Pagination, Inheritance, Auditing** | [[04_Spring_Data_JPA_Transactions]] (Q1–Q4) | [[2-Hibernate vs Spring Data & JPA]], [[42-28. Explain Hibernate First-Level Cache.]], [[9.0-PAGINATION]], [[15-@SuberBUilder and Auditing]] |
| **N+1, `@EntityGraph`, `@BatchSize`, `MultipleBagFetchException`** | [[04_Spring_Data_JPA_Transactions]] (Q5), [[07_Cross_Topic_Scenarios]] (S2) | [[18-N+1 Problem]], [[19-@EntityGraph (annotation)]], [[22-@BatchSize]], [[23-MultipleBagFetchException]] |
| **`@Transactional`, Self-Invocation, Propagation, Isolation, Locking, Flyway** | [[04_Spring_Data_JPA_Transactions]] (Q6–Q9), [[99_Gaps_And_Additions]] (4–5) | [[15-Transactions]], [[19-What happens when a transactional method calls another transactional method  and why?]], [[115-Optimistic Locking]], [[19-Flyway]] |
| **Spring Security, Filter Chain, JWT, `@PreAuthorize`, `401/403`, CSRF, Revocation** | [[05_Spring_Security_JWT]] (Q1–Q8), [[99_Gaps_And_Additions]] (9) | [[0-FLOW]], [[2-ITI Security]], [[3.7.4-HwtSecurityFilter]], [[11-@PreAuthorized]], [[113-AuthenticationEntryPoint interface in Spring Security]], [[4-CSRF]] |
| **Redis Cache, AOP (`@Aspect`), Async/Events, Testing, Spring AI** | [[06_AOP_Caching_Events_Testing]] (Q1–Q5), [[99_Gaps_And_Additions]] (6–8) | [[8-Caching Notes]], [[9- test cache]], [[implementation]], [[6-Advisors]] |
| **End-to-End Production Scenarios** | [[07_Cross_Topic_Scenarios]] (S1–S10) | Combines `SkillHub` (`Courses_Pilot`) + Core + JPA + Security + Cache |

---

## 📅 Suggested Study Order (7-Day Sprint)

1. **Day 1 — Core & Proxies:** [[01_Core_Container_IoC_DI_Beans]] (ركز جداً على Q5 Scopes و Q7 Lifecycle و Q8 Proxies لأن كل الباقي مبني عليهم).
2. **Day 2 — Spring Boot & MVC:** [[02_Spring_Boot_AutoConfig_Starters]] + [[03_Spring_MVC_REST]] (اربط `@Conditional*` و`Filter` vs `Interceptor` و`@Valid` vs `@Validated`).
3. **Day 3 — JPA Internals & N+1:** [[04_Spring_Data_JPA_Transactions]] (Q1–Q5: Dirty Checking, Pagination, `@EntityGraph`, `@BatchSize`, `MultipleBagFetchException`).
4. **Day 4 — Transactions, Locking & Flyway:** [[04_Spring_Data_JPA_Transactions]] (Q6–Q9) + [[99_Gaps_And_Additions]] (أقسام 4 و 5).
5. **Day 5 — Spring Security & JWT:** [[05_Spring_Security_JWT]] (Q1–Q8) + [[99_Gaps_And_Additions]] (قسم 9).
6. **Day 6 — Caching, AOP, Events, Testing & Gaps:** [[06_AOP_Caching_Events_Testing]] + باقي [[99_Gaps_And_Additions]].
7. **Day 7 — Mock Interview Simulation:** [[07_Cross_Topic_Scenarios]] (حاول تحل كل سيناريو بصوت عالي قبل ما تقرأ الإجابة!).
