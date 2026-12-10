# 04 — Spring Data JPA, Hibernate, N+1 & Transactions

> [!tip] إزاي تذاكر الملف ده؟
> ده من أتقل الملفات في أي انترفيو Spring. الأسئلة بتغطي **Hibernate Internals**, **N+1 & MultipleBagFetchException**, **`@Transactional` & Self-Invocation**, **Propagation & Isolation**, **Locking**, و**Flyway** — وكلها مربوطة بأمثلة `Author`, `Book`, `Course`, `Section`, `Lesson`, `Enrollment` من ملاحظاتك.

---

## Q1 (Easy): JPA vs Hibernate vs Spring Data JPA & The `int` vs `Integer` ID Trap

> [!question] Interview Question
> **Explain the difference between JPA, Hibernate, and Spring Data JPA. How does `UserRepository` work without you writing an implementation class, and why should an `@Entity`'s `@Id` be `Integer`/`Long` instead of primitive `int`/`long`?**

### 1. Short Answer
**JPA** is the specification (interfaces/annotations), **Hibernate** is the ORM implementation that generates SQL over JDBC, and **Spring Data JPA** is the abstraction layer on top that eliminates DAO boilerplate by generating a **runtime proxy** (`SimpleJpaRepository`) for your `JpaRepository` interface. You must use wrapper types (`Integer`/`Long`) for `@Id` because `save()` checks if `id == null` to decide between `INSERT` (`persist`) and `UPDATE` (`merge`); a primitive `int` defaults to `0` (not `null`), which tricks Hibernate into thinking it's an existing detached entity!

### 2. Detailed Explanation
الهرم ده مهم جداً في الانترفيو:
`Spring Data JPA` (Abstraction) → `JPA` (Specification/Rules) → `Hibernate` (Implementation) → `JDBC` → `Database`.

لما بتكتب `public interface UserRepository extends JpaRepository<User, Long>`، أنت مكتبتش أي كود SQL ولا `UserRepositoryImpl`. في الـ Runtime، Spring Data JPA بيعمل **Dynamic Proxy** مبني على `SimpleJpaRepository` وينفذ `save()`, `findById()`, وDerived Queries تلقائياً.

**ليه `Integer` / `Long` بدل `int` / `long` في `@Id`؟**
لما تنادي `userRepository.save(user)`:
- لو `user.getId() == null` → Hibernate بيعمل `entityManager.persist(user)` (**`INSERT`**).
- لو `user.getId() != null` → Hibernate بيعمل `entityManager.merge(user)` (**`UPDATE`**).
لو استخدمت `int id`، القيمة الافتراضية ليه `0` مش `null`، فممكن يحصل تضارب في حالة الكيان (New vs Detached)!

### 3. Code Example

```java
@Entity
@Table(name = "users")
@Getter @Setter @NoArgsConstructor
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id; // Wrapper Long (null before save -> INSERT), NEVER primitive long!

    private String name;
    private String email;
}

public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmail(String email);
}
```

### 4. Diagram

```mermaid
flowchart TD
    App["Service calls userRepository.save(user)"] --> Proxy["Spring Data Runtime Proxy (SimpleJpaRepository)"]
    Proxy --> Check{"user.getId() == null?"}
    Check -- "Yes (null)" --> Persist["entityManager.persist() -> SQL INSERT"]
    Check -- "No (has ID)" --> Merge["entityManager.merge() -> SQL SELECT + UPDATE"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** الخلط بين JPA (مواصفة) وHibernate (تنفيذ)، أو استخدام `deleteAll()` (بتمسح صف صف بـ N+1 queries) بدل `deleteAllInBatch()` (query واحدة).
- **اللي الانترفيور بيختبره:** فهمك لآلية عمل `JpaRepository` من جوه وسلوك `save()`.

### 6. Source
- [[2-Hibernate vs Spring Data & JPA]]
- [[4-Repository]]
- [[3-What happened behind scenes in JPA]]
- [[z-notes]]

---

## Q2 (Medium): `EntityManager`, Persistence Context, First-Level Cache & Dirty Checking

> [!question] Interview Question
> **Inside a `@Transactional` method, you load an `Author`, call `author.setFirstname("Ali")`, and NEVER call `authorRepository.save(author)`. Why does the database still get updated? Explain Persistence Context, First-Level Cache, and Dirty Checking.**

### 1. Short Answer
The **Persistence Context** (managed by `EntityManager`) acts as a **First-Level Cache** scoped to the current transaction/session. When you fetch `Author`, it enters the **Managed** state and Hibernate keeps a snapshot of its original field values. At transaction commit (flush), Hibernate runs **Dirty Checking**—comparing the current object against the snapshot—and automatically executes an `UPDATE` SQL statement if any field changed, without needing `save()`.

### 2. Detailed Explanation
مفهوم الـ **Persistence Context** هو قلب Hibernate:
1. **First-Level Cache**: شغال دايماً ومينفعش يتقفل. لو عملت `findById(1)` مرتين جوه نفس الـ `@Transactional` method، Hibernate هيعمل `SELECT` واحدة بس من الـ DB، والمرة التانية هيرجع نفس الـ object من الـ Cache!
2. **Dirty Checking**: طول ما الـ Entity في حالة **Managed** جوه الـ Persistence Context، Hibernate مراقبه. أول ما الـ `@Transactional` تخلص وتعمل Commit، بيعمل مقارنة مع الـ Snapshot ولو لقى تغيير في `firstname` يبعت `UPDATE authors SET firstname = 'Ali' WHERE id = ?`.
3. **ليه `@Transactional(readOnly = true)` أسرع؟** لأنه بيقول لـ Hibernate: "متعملش Snapshot ومتعملش Dirty Checking"، فبيوفر CPU وMemory!

### 3. Code Example

```java
@Service
@RequiredArgsConstructor
public class AuthorServiceImpl {

    private final AuthorRepository authorRepository;

    @Transactional // Opens Persistence Context (1st-level cache)
    public void updateAuthorName(Integer id, String newName) {
        Author author = authorRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Author not found"));

        // Second call in same transaction hits 1st-level cache (NO second SQL SELECT!)
        Author cachedAuthor = authorRepository.findById(id).orElseThrow();

        author.setFirstname(newName);
        // No repository.save(author) needed! Dirty Checking flushes UPDATE on commit.
    }
}
```

### 4. Diagram

```mermaid
sequenceDiagram
    participant S as Service (@Transactional)
    participant PC as Persistence Context (1st-Level Cache)
    participant DB as Database

    S->>PC: findById(1)
    PC->>DB: SELECT * FROM authors WHERE id = 1
    DB-->>PC: Row data -> Store Managed Entity + Snapshot
    PC-->>S: Return Author
    S->>S: author.setFirstname("Ali")
    S->>PC: Transaction Commit -> Dirty Checking
    PC->>DB: UPDATE authors SET firstname='Ali' WHERE id=1
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** نسيان أن `save()` ضرورية لو الـ Entity **Detached** (مثلاً جاية من Controller أو من بره الـ Transaction)، أما لو **Managed** جوه `@Transactional` فـ Dirty Checking كفاية.
- **اللي الانترفيور بيختبره:** فهمك لـ **Entity States (Transient, Managed, Detached, Removed)** و**Dirty Checking**.

### 6. Source
- [[42-28. Explain Hibernate First-Level Cache.]]
- [[43-Entity Manager]]
- [[44-What is Dirty Cheking in Hibernate ?]]
- [[15-Transactions]]

---

## Q3 (Medium): Derived Queries vs `@Query` (JPQL / Native SQL) & Pagination (`Page<T>` vs `PageResponse<T>`)

> [!question] Interview Question
> **When should you switch from Derived Query Methods to `@Query` (JPQL vs Native SQL), what annotations are required for `UPDATE`/`DELETE` `@Query` methods, and why should you return a custom `PageResponse<T>` record instead of Spring's `Page<T>` directly?**

### 1. Short Answer
Use **Derived Queries** (`findByStatusAndTitleContainingIgnoreCase`) for simple 1–3 condition queries, **JPQL `@Query`** (entity-based, DB-agnostic) for complex joins/aggregations/DTO projections, and **Native SQL** (`nativeQuery = true`) only for DB-specific features. `UPDATE`/`DELETE` `@Query` methods require both **`@Modifying`** and **`@Transactional`**. You should map `Page<Entity>` to a custom immutable `PageResponse<T>` record instead of returning `Page<T>` directly so your JSON contract stays stable, hides internal Spring `Pageable` metadata, and avoids Jackson serialization warnings.

### 2. Detailed Explanation
1. **Derived vs JPQL vs Native**:
   - لو اسم الميثود بقى طويل جداً زي `findByNameAndAgeGreaterThanOrderByAgeDesc`، حوّله لـ `@Query` JPQL عشان القراءة.
   - في JPQL بتكتب اسم الـ **Entity والكلاس والـ fields** (`SELECT c FROM Course c WHERE c.status = :status`)، مش اسم الجدول في SQL!
   - في الـ Mutating queries (`UPDATE` / `DELETE`)، لازم تحط `@Modifying` (ولو احتجت تمسح الـ Persistence Context بعد التحديث حط `clearAutomatically = true`) + `@Transactional`.
2. **Pagination**:
   - في الـ Production، مينفعش ترجع `List<Course>` من غير `Pageable` لأن لو عندك 100 ألف كورس السيرفر هيقع (`OutOfMemoryError`).
   - بتبعت `PageRequest.of(page, size, Sort.by("createdAt").descending())`، ودايماً حط حد أقصى للـ `size` (مثلاً `size > 50` مرفوض) عشان محدش يبعت `?size=1000000` يوقع الـ DB!

### 3. Code Example

```java
public interface CourseRepository extends JpaRepository<Course, Long> {

    // JPQL with Enum parameter & Pageable
    @Query("SELECT c FROM Course c WHERE c.status = :status AND c.price <= :maxPrice")
    Page<Course> findPublishedUnderPrice(
            @Param("status") CourseStatus status,
            @Param("maxPrice") BigDecimal maxPrice,
            Pageable pageable);

    // Mutating query MUST have @Modifying + @Transactional
    @Modifying(clearAutomatically = true)
    @Transactional
    @Query("UPDATE Course c SET c.status = :status WHERE c.id = :id")
    int updateStatus(@Param("id") Long id, @Param("status") CourseStatus status);
}

// Custom immutable PageResponse record
public record PageResponse<T>(
        List<T> content, int page, int size, long totalElements, int totalPages, boolean last
) {
    public static <T> PageResponse<T> of(Page<T> pageData) {
        return new PageResponse<>(
                pageData.getContent(), pageData.getNumber(), pageData.getSize(),
                pageData.getTotalElements(), pageData.getTotalPages(), pageData.isLast()
        );
    }
}
```

### 4. Diagram

```mermaid
flowchart LR
    Req["GET /api/courses?page=0&size=10"] --> Ctrl["Controller (Caps size <= 50)"]
    Ctrl --> Svc["Service creates PageRequest.of(0, 10, Sort)"]
    Svc --> Repo["Repository executes LIMIT 10 OFFSET 0 + COUNT(*)"]
    Repo --> Map["page.map(courseMapper::toResponse)"]
    Map --> Res["PageResponse<CourseResponse> inside ApiResponse"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** نسيان `@Modifying` على `UPDATE`/`DELETE` `@Query` (Spring بيحاول ينفذها كـ `SELECT` ويضرب Exception)، أو نسيان أن `page` في Spring **0-based**.
- **اللي الانترفيور بيختبره:** هل بتحمي الـ DB من الـ unbounded queries والـ `size` الكبير؟

### 6. Source
- [[7-Derived Query Methods]]
- [[8-Custom Queries]]
- [[9.0-PAGINATION]]
- [[10-Spring Data JPA Queries في الـ Repository]]

---

## Q4 (Medium): Entity Design — `@MappedSuperclass`, `@SuperBuilder`, Auditing & Lifecycle Callbacks

> [!question] Interview Question
> **In `SkillHub`, `Course` and `Lesson` extend `BaseEntity` (`id`, `createdAt`, `updatedAt`, `createdBy`). Why is `BaseEntity` annotated with `@MappedSuperclass` instead of `@Entity`, why did `@Builder` fail on `Course` until you switched to `@SuperBuilder`, and when should you use `@PrePersist` vs Bean Validation (`@Valid`)?**

### 1. Short Answer
`@MappedSuperclass` shares common fields and JPA mappings (`id`, audit columns) with child entities **without creating a `base_entity` table** in the database (unlike `@Entity` inheritance strategies like `JOINED` or `SINGLE_TABLE`). Lombok's `@Builder` cannot set fields inherited from a superclass, so **`@SuperBuilder`** is required on both `BaseEntity` and `Course`. Use `@Valid` on DTOs for API input validation, and `@PrePersist`/`@PreUpdate` for **domain invariants** (e.g., `validateProgress()` 0–100) that must hold regardless of where the entity is saved.

### 2. Detailed Explanation
1. **JPA Inheritance vs `@MappedSuperclass`**:
   - `@MappedSuperclass`: ملوش جدول في الـ DB ومينفعش تعمل عليه `BaseEntityRepository`. كل جدول (`courses`, `lessons`) بياخد الأعمدة دي جواه.
   - لو محتاج Polymorphic Queries (مثلاً `SELECT p FROM Person p` يرجع `Customer` و`Worker`)، ساعتها تستخدم `@Entity` + `@Inheritance(strategy = InheritanceType.JOINED)` أو `SINGLE_TABLE`.
2. **JPA Auditing**:
   - بتفعل `@EnableJpaAuditing(auditorAwareRef = "auditorProvider")` في `JpaConfig`.
   - بتحط `@EntityListeners(AuditingEntityListener.class)` على `BaseEntity`، ومعاهم `@CreatedDate`, `@LastModifiedDate`, `@CreatedBy`, `@LastModifiedBy`.
   - *ملحوظة:* الـ Auditing بيشتغل مع `save()`، ومش بيشتغل مع Native SQL queries!
3. **`@PrePersist` / `@PreUpdate`**: بتتنفذ أوتوماتيك قبل `INSERT` / `UPDATE` (مثلاً `normalizeEmail()` أو التأكد إن `progressPercentage` بين 0 و 100 في `Enrollment`).

### 3. Code Example

```java
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
@SuperBuilder
@Getter @Setter @NoArgsConstructor
public abstract class BaseEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @CreatedDate
    @Column(nullable = false, updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    private LocalDateTime updatedAt;
}

@Entity
@SuperBuilder // Allows setting BaseEntity fields via Course.builder()
@Getter @Setter @NoArgsConstructor
public class Enrollment extends BaseEntity {
    private Integer progressPercentage;

    @PrePersist
    @PreUpdate
    private void validateProgress() {
        if (progressPercentage != null && (progressPercentage < 0 || progressPercentage > 100)) {
            throw new IllegalArgumentException("Progress must be between 0 and 100");
        }
    }
}
```

### 4. Diagram

```mermaid
classDiagram
    class BaseEntity {
        <<MappedSuperclass>>
        +Long id
        +LocalDateTime createdAt
        +LocalDateTime updatedAt
    }
    class Course {
        +String title
    }
    class Enrollment {
        +Integer progressPercentage
        +validateProgress()
    }
    BaseEntity <|-- Course
    BaseEntity <|-- Enrollment
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** نسيان `@EnableJpaAuditing` في `JpaConfig` (الـ `createdAt` هيفضل `null`!)، أو نسيان `@Builder.Default` على `List<Section> sections = new ArrayList<>();` (Lombok `@Builder` بيسيبها `null` من غير `@Builder.Default`!).
- **اللي الانترفيور بيختبره:** خبرتك العملية في بناء Entities حقيقية مع Lombok وJPA Auditing.

### 6. Source
- [[5-JPA Inheritance & Entity Design in Spring Data JPA]]
- [[15-@SuberBUilder and Auditing]]
- [[18-LifeCycle callBacks]]
- [[21-@Builder.default]]

---

## Q5 (Hard): The N+1 Query Problem, `@EntityGraph`, `@BatchSize` & `MultipleBagFetchException`

> [!question] Interview Question
> **In `SkillHub`, loading 10 courses and iterating over their `sections` and `lessons` triggers 71 SQL queries (N+1 problem). Why is `@OneToMany` `LAZY` by default, why does fetching both `sections` and `sections.lessons` in one `@NamedEntityGraph` throw `MultipleBagFetchException`, and how do you solve it cleanly?**

### 1. Short Answer
`@OneToMany` is `LAZY` by default to prevent loading thousands of child rows unnecessarily. However, accessing lazy collections inside a loop triggers **1 query for parents + N queries for children (N+1)**. Fetching two `List` (`Bag`) collections simultaneously via `JOIN FETCH` or `@EntityGraph` throws **`MultipleBagFetchException`** because Hibernate cannot deduplicate a Cartesian product of two `List`s. The clean fix is fetching `instructor` and `sections` with **`@EntityGraph`** (1 query) and annotating `Section.lessons` with **`@BatchSize(size = 25)`** (1 batched `WHERE section_id IN (...)` query), reducing 71 queries to **2 queries**!

### 2. Detailed Explanation
السيناريو ده كلاسيكي في الـ Production:
1. **المشكلة (N+1)**: عملت `courseRepository.findAll()` (Query 1 جابت 10 كورسات). جوه الـ Mapper عملت `course.getSections()` لكل كورس → Hibernate ضرب 10 queries إضافية، ولكل Section جاب الـ `lessons` → ضرب 60 query! المجموع: 71 query!
2. **ليه منخليش `@OneToMany(fetch = EAGER)`؟** لأن `EAGER` هيحمل الـ sections في كل حتة حتى لو مش محتاجها، ولسه بيعمل N+1 في JPQL queries، وبيدمر الـ Memory. وكمان `@ManyToOne` افتراضياً `EAGER` في JPA، فالأفضل تخليه `FetchType.LAZY`!
3. **كارثة `MultipleBagFetchException`**: في Hibernate، أي `List<T>` من غير `@OrderColumn` اسمه **Bag**. لو حاولت تعمل `JOIN FETCH` أو `@EntityGraph` على `sections` و`sections.lessons` في نفس الـ Query، Hibernate بيرفض ويرمي `MultipleBagFetchException` (بسبب الـ Cartesian Product).
4. **الحل الذهبي في ملاحظاتك**:
   - استخدم `@NamedEntityGraph("Course.details")` أو `@EntityGraph(attributePaths = {"instructor", "sections"})` لجلب الأب والمستوى الأول في Query واحدة.
   - حط **`@BatchSize(size = 25)`** على `List<Lesson> lessons` في `Section` عشان Hibernate يجمعهم في Query واحدة بـ `WHERE section_id IN (1, 2, ..., 25)`.
   - *ملحوظة Pagination:* لو عملت `JOIN FETCH` على `@OneToMany` مع `Pageable`، Hibernate هيحذرك (`HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory!`) ويعمل Pagination في الـ Memory! ساعتها `@BatchSize` أو Two-step ID pagination هو الحل الآمن.

### 3. Code Example

```java
@Entity
@NamedEntityGraph(
    name = "Course.details",
    attributeNodes = {
        @NamedAttributeNode("instructor"),
        @NamedAttributeNode("sections") // Fetch 1 level of List here
    }
)
public class Course extends BaseEntity {
    @ManyToOne(fetch = FetchType.LAZY)
    private User instructor;

    @OneToMany(mappedBy = "course", cascade = CascadeType.ALL, orphanRemoval = true)
    @Builder.Default
    private List<Section> sections = new ArrayList<>();
}

@Entity
public class Section extends BaseEntity {
    @OneToMany(mappedBy = "section", cascade = CascadeType.ALL, orphanRemoval = true)
    @BatchSize(size = 25) // Loads lessons for 25 sections in ONE "WHERE section_id IN (...)" query!
    @Builder.Default
    private List<Lesson> lessons = new ArrayList<>();
}
```

### 4. Diagram

```mermaid
flowchart TD
    Q["Load 10 Courses + Sections + Lessons"] --> Bad["Naive Lazy Loop: 1 + 10 + 60 = 71 SQL Queries"]
    Q --> Bag["EntityGraph on 2 Lists: MultipleBagFetchException!"]
    Q --> Good["@EntityGraph(sections) + @BatchSize(25) on lessons"]
    Good --> Q1["Query 1: Courses LEFT JOIN Sections"]
    Good --> Q2["Query 2: Lessons WHERE section_id IN (...)"]
    Q1 & Q2 --> Total["Total: 2 Queries!"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** نسيان أن `attributePaths` في `@EntityGraph` لازم يطابق **اسم الـ Java field** (زي `"course.instructor"` مش اسم العمود في الـ DB)، أو استخدام `JOIN FETCH` على Collection مع `Pageable`.
- **اللي الانترفيور بيختبره:** عمق فهمك لأداء Hibernate في المشاريع الحقيقية.

### 6. Source
- [[18-N+1 Problem]]
- [[16-Why @OneToMany always Lazy]]
- [[19-@EntityGraph (annotation)]]
- [[20-@EntityGraph 2]]
- [[22-@BatchSize]]
- [[23-MultipleBagFetchException]]

---

## Q6 (Hard): `@Transactional` Internals, Self-Invocation Trap & Checked Exception Rollback

> [!question] Interview Question
> **How does `@Transactional` work internally? Suppose `methodA()` (non-transactional) inside `OrderService` calls `this.methodB()` (annotated with `@Transactional`). What happens if `methodB()` throws a `RuntimeException` vs a checked `IOException`?**

### 1. Short Answer
`@Transactional` works via a **Spring AOP Proxy** wrapping the bean. External callers hit the proxy, which opens a transaction, delegates to the target method, and commits or rolls back. However, when `methodA()` calls **`this.methodB()`** (self-invocation), the call bypasses the proxy completely, so `@Transactional` on `methodB()` is **ignored** and nothing rolls back! Furthermore, even when the proxy *is* invoked, Spring only rolls back by default on **unchecked exceptions (`RuntimeException` / `Error`)**, NOT checked exceptions like `IOException` unless `rollbackFor = Exception.class` is set.

### 2. Detailed Explanation
السؤال ده من أشهر أسئلة الانترفيو على الإطلاق لأنه بيربط **AOP Proxies** + **Transactions** + **Java Exceptions**:

1. **مشكلة Self-Invocation**: لما `Controller` ينادي `orderService.methodA()`، النداء بيمر على الـ **Proxy**. لكن جوه `methodA()`، لما تكتب `methodB()` (يعني `this.methodB()`), أنت بتكلم الـ object الأصلي مباشرة وبـتتخطى الـ Proxy! فبالتالي Spring مبيفتحش Transaction.
   - **الحلول:** نقل `methodB()` لـ Service تاني (`PaymentService`)، أو حقن self-reference بحذر، أو الأفضل تنظيم الـ `@Transactional` على الميثود الخارجية (`methodA()`).
2. **Checked vs Unchecked Rollback**:
   - `RuntimeException` & `Error` → **Rollback تلقائي**.
   - Checked Exception (`IOException`, `SQLException`) → **Commit** (مش بيعمل Rollback!) إلا لو كتبت `@Transactional(rollbackFor = Exception.class)`.

### 3. Code Example

```java
@Service
public class OrderService {

    public void methodA() {
        // Calls this.methodB() directly -> BYPASSES Proxy! @Transactional is IGNORED!
        methodB();
    }

    @Transactional(rollbackFor = Exception.class) // Rolls back on checked exceptions too
    public void methodB() throws IOException {
        // DB save 1
        throw new IOException("Disk error"); // Would NOT rollback without rollbackFor!
    }
}
```

### 4. Diagram

```mermaid
flowchart LR
    Ctrl["Controller"] --> Proxy["OrderService Proxy"]
    Proxy --> A["methodA() (no @Transactional)"]
    A -- "this.methodB() bypasses Proxy!" --> B["methodB() (@Transactional IGNORED!)"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** وضع `@Transactional` على `private` method (الـ Proxy مبيعملش override للـ `private`، فبيتجاهلها بصمت)، أو مسك `RuntimeException` بـ `try/catch` جوه الميثود من غير إعادة رميه (ساعتها الـ Proxy ميعرفش إن فيه خطأ حصل ويعمل Commit!).
- **اللي الانترفيور بيختبره:** هل فاهم حدود الـ Spring Proxy وسلوك الـ Rollback؟

> [!tip] Follow-up Questions
> - **Follow-up:** What if `methodA()` *is* `@Transactional` and calls `auditService.log()` which has `@Transactional(propagation = Propagation.REQUIRES_NEW)`? → Leads to [[#Q7 (Hard): Transaction Propagation & Isolation Levels]].

### 6. Source
- [[15-Transactions]]
- [[19-What happens when a transactional method calls another transactional method  and why?]]
- [[39-Checked vs UnChecked Exceptions]]

---

## Q7 (Hard): Transaction Propagation & Isolation Levels

> [!info] Not in your notes: added to complete the topic
> تفاصيل الـ Propagation و الـ Isolation Levels مضافة لاستكمال موضوع الـ Transactions. راجع [[99_Gaps_And_Additions#4. Transaction Propagation & Isolation Levels]].

> [!question] Interview Question
> **You have an `enrollStudent()` method (`@Transactional`) that calls `auditService.saveAuditLog()`. Even if `enrollStudent()` fails and rolls back, you still want the audit log saved in the DB. Which `Propagation` setting do you use, and what are the 4 SQL Isolation Levels?**

### 1. Short Answer
Annotate `saveAuditLog()` with **`@Transactional(propagation = Propagation.REQUIRES_NEW)`** (and keep it in a separate service bean so the proxy is invoked). `REQUIRES_NEW` suspends the outer transaction and opens an independent physical transaction that commits even if the outer transaction rolls back. The 4 standard isolation levels (`READ_UNCOMMITTED`, `READ_COMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE`) trade off concurrency vs preventing Dirty Reads, Non-Repeatable Reads, and Phantom Reads.

### 2. Detailed Explanation

| Propagation | السلوك | مثال عملي |
|---|---|---|
| **`REQUIRED`** (Default) | لو فيه Transaction شغالة، ينضم ليها؛ لو مفيش، يفتح واحدة جديدة | أغلب الـ Service methods |
| **`REQUIRES_NEW`** | يوقف الـ Transaction الحالية مؤقتاً ويفتح واحدة **جديدة مستقلة** | `AuditLogService` أو `PaymentAttemptLog` اللي لازم يتسجل حتى لو الطلب فشل |
| **`MANDATORY`** | لازم يكون فيه Transaction مفتوحة قبله وإلا يرمي Exception | ميثود مساعدة مينفعش تتنادى لوحدها |
| **`SUPPORTS`** / **`NOT_SUPPORTED`** | يشتغل معاها لو موجودة / يوقفها لو موجودة | قراءة تقارير خارج Transaction |

**Isolation Levels:**
- **`READ_COMMITTED`** (افتراضي PostgreSQL/Oracle): يمنع Dirty Read.
- **`REPEATABLE_READ`** (افتراضي MySQL InnoDB): يمنع Dirty Read و Non-Repeatable Read.
- **`SERIALIZABLE`**: أعلى أمان (يمنع Phantom Read) لكن أبطأ أداء.

### 3. Code Example

```java
@Service
@RequiredArgsConstructor
public class AuditService {
    private final AuditRepository auditRepository;

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void logAttempt(String action) {
        auditRepository.save(new AuditLog(action)); // Commits independently!
    }
}
```

### 4. Diagram

```mermaid
sequenceDiagram
    participant E as EnrollmentService (TX 1)
    participant A as AuditService (REQUIRES_NEW -> TX 2)
    participant DB as Database

    E->>E: Begin TX 1
    E->>A: call logAttempt()
    A->>DB: Suspend TX 1 -> Begin TX 2 -> INSERT AuditLog -> Commit TX 2!
    E->>E: Exception occurs -> Rollback TX 1
    Note over DB: Enrollment rolled back, AuditLog persisted!
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** وضع `REQUIRES_NEW` في نفس الكلاس (Self-invocation هتتجاهله!)، أو نسيان إن `REQUIRES_NEW` بياخد **Connection تانية** من HikariCP Pool (ممكن يعمل Connection Pool Deadlock لو الـ Pool صغير!).
- **اللي الانترفيور بيختبره:** قدرتك على تصميم Transactions متداخلة بأمان.

### 6. Source
- [[99_Gaps_And_Additions#4. Transaction Propagation & Isolation Levels]]

---

## Q8 (Hard): Concurrency Control — Optimistic Locking (`@Version`) vs Pessimistic Locking & Soft Delete

> [!question] Interview Question
> **Two admins open the same `Course` (or two users try to book the last seat) at the exact same time and click Save. Without locking, the second save silently overwrites the first ("Lost Update"). How does `@Version` Optimistic Locking prevent this, when would you use Pessimistic Locking instead, and how does Soft Deletion work in JPA?**

### 1. Short Answer
**Optimistic Locking** adds a `@Version` column to the entity; Hibernate includes `WHERE id = ? AND version = ?` in the `UPDATE` statement and increments the version. If another transaction already updated it, 0 rows match and Hibernate throws `OptimisticLockException` (`ObjectOptimisticLockingFailureException`), preventing lost updates without holding DB locks. Use **Pessimistic Locking** (`@Lock(LockModeType.PESSIMISTIC_WRITE)` -> `SELECT ... FOR UPDATE`) when contention is very high (e.g., inventory/wallet balance). **Soft Deletion** marks rows with `deleted = true` or `deleted_at` (via `@SQLDelete` and `@SQLRestriction`) instead of `DELETE FROM` to preserve audit history.

### 2. Detailed Explanation
1. **Optimistic Locking (`@Version`)**: مناسب لما التضارب نادر (Read-heavy). مبيعملش Lock في الـ DB، بس بيتأكد وقت الـ `UPDATE` إن محدش عدل الصف قبلك.
2. **Pessimistic Locking**: مناسب للعمليات المالية أو المخزون اللي فيها تنافس عالي جداً، لأنه بيقفل الصف في الـ DB (`FOR UPDATE`) لحد ما الـ Transaction تخلص.
3. **Soft Delete**: في مشاريع زي `SkillHub`، لو حذفت `Course` أو `User` بـ Hard Delete (`deleteById`)، كل الـ `Enrollments` وتاريخ الدفع هيتكسر! فبنضيف `deleted = false` أو `deletedAt` ونفلتره تلقائياً.

### 3. Code Example

```java
@Entity
@SQLDelete(sql = "UPDATE courses SET deleted = true WHERE id = ? AND version = ?")
@SQLRestriction("deleted = false")
public class Course extends BaseEntity {
    private String title;

    @Version
    private Long version; // Optimistic Locking!

    private boolean deleted = false;
}
```

### 4. Diagram

```mermaid
sequenceDiagram
    participant U1 as User 1 (reads v=1)
    participant U2 as User 2 (reads v=1)
    participant DB as Database (Course v=1)

    U1->>DB: UPDATE courses SET title='A', version=2 WHERE id=5 AND version=1
    DB-->>U1: 1 row updated (Success!)
    U2->>DB: UPDATE courses SET title='B', version=2 WHERE id=5 AND version=1
    DB-->>U2: 0 rows updated -> OptimisticLockException!
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** نسيان التعامل مع `ObjectOptimisticLockingFailureException` في `GlobalExceptionHandler` (ترجع `409 Conflict` مش `500`).
- **اللي الانترفيور بيختبره:** وعيك بمشاكل الـ Concurrency وحماية سلامة البيانات.

### 6. Source
- [[115-Optimistic Locking]]
- [[108-Soft & Hard Deletion]]
- [[99_Gaps_And_Additions#5. Pessimistic Locking & HikariCP]]

---

## Q9 (Medium): `hibernate.ddl-auto` vs Flyway Database Migrations

> [!question] Interview Question
> **Why is `spring.jpa.hibernate.ddl-auto=update` dangerous in production, and how does Flyway solve this using `flyway_schema_history` and `ddl-auto=validate`?**

### 1. Short Answer
`ddl-auto=update` cannot safely drop columns, rename columns without data loss, or migrate existing data, and can cause unexpected schema locks in production. **Flyway** acts like "Git for your database": you write versioned SQL scripts (`V1__init_database.sql`, `V2__update_lessons_table.sql`) in `src/main/resources/db/migration`. At startup, Flyway tracks executed scripts and checksums in **`flyway_schema_history`**, applies only new versions, and then Hibernate runs **`ddl-auto=validate`** to verify your `@Entity` classes match the DB schema.

### 2. Detailed Explanation
في `Courses_Pilot` استخدمنا `V2__update_lessons_table.sql` مع Flyway:
- قواعد التسمية الصارمة: `V{رقم}__{وصف}.sql` (لازم **2 underscores `__`** بعد الرقم!).
- ممنوع تعدل ملف SQL اتنفذ قبل كده على الـ DB؛ لأن Flyway بيحسب **Checksum** ولو اتغير هيرفض يشتغل ويضرب error! لو عايز تعدل، اعمل `V3__...sql` جديد.
- في `application.properties`:
  - `spring.jpa.hibernate.ddl-auto=validate`
  - `spring.flyway.baseline-on-migrate=true` (لو بتدخل Flyway على DB فيها جداول موجودة أصلاً).

### 3. Code Example

```sql
-- src/main/resources/db/migration/V2__update_lessons_table.sql
ALTER TABLE lessons ADD COLUMN is_preview BOOLEAN NOT NULL DEFAULT FALSE;
```

```properties
spring.jpa.hibernate.ddl-auto=validate
spring.flyway.enabled=true
```

### 4. Diagram

```mermaid
flowchart LR
    Start["App Startup"] --> Flyway["Flyway checks flyway_schema_history"]
    Flyway --> Apply["Applies V2__update_lessons_table.sql (if not applied)"]
    Apply --> Hibernate["Hibernate ddl-auto=validate checks @Entity vs DB"]
    Hibernate --> Ready["App Ready"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** كتابة underscore واحدة (`V1_init.sql` بدل `V1__init.sql`) أو تعديل migration قديم بعد ما اتعمله push.
- **اللي الانترفيور بيختبره:** جاهزيتك للعمل في فرق حقيقية وبيئات Production.

### 6. Source
- [[19-Flyway]]
- [[19.1-Flyway =>2]]
- [[0-Project Details]]
