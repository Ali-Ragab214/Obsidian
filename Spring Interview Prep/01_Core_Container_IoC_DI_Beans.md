# 01 — Spring Core Container, IoC, DI, Beans & Proxies

> [!tip] إزاي تذاكر الملف ده؟
> الأسئلة مترتبة من **Easy → Medium → Hard → Production Scenario**. كل سؤال بيربط بين مفهومين أو أكتر، وفيه **Short Answer** تقوله بصوت عالي في الانترفيو، وبعده الشرح المفصل بأمثلة ملاحظاتك (`Car`/`Engine`, `INotificationService`, `Counter`).

---

## Q1 (Easy): Tight Coupling vs Loose Coupling & Manual DI vs Spring IoC Container

> [!question] Interview Question
> **What is the difference between Loose Coupling (with manual Dependency Injection) and Spring's IoC Container? If I already use an `Engine` interface in my `Car` class, why do I still need Spring IoC?**

### 1. Short Answer
Using an interface (`Engine`) achieves **Loose Coupling** and manual **Dependency Injection**, so `Car` doesn't depend on a concrete `PetrolEngine`. However, you still have to manually instantiate and wire every object with `new` across hundreds of classes. Spring's **IoC Container** takes over object creation, wiring, and lifecycle management automatically via `@Component` and DI.

### 2. Detailed Explanation
في البرمجة العادية، لو `Car` عمل `new PetrolEngine()` جواه، ده **Tight Coupling** — لو حبيت تغير لـ `ElectricEngine` أو `DieselEngine` هتضطر تعدل جوه كلاس `Car` نفسه.

لما عملنا `interface Engine` وبعتنا الـ `Engine` للـ `Car` في الـ Constructor، إحنا كده حققنا **Loose Coupling + Manual DI**. بس المشكلة إن في مشروع فيه `200 class` و `150 dependency`، مين اللي هيعمل `new` لكل دول ويربطهم ببعض بالترتيب الصح؟ **أنت!**

هنا بييجي دور **Spring IoC Container** (`ApplicationContext`):
- مبدأ **Inversion of Control (IoC)**: بدل ما الكود بتاعك هو اللي يتحكم في إنشاء الـ objects (`new`)، بتسيب التحكم لـ Spring.
- بتحط `@Component` (أو `@Service` / `@Repository`) على الكلاسات، وSpring وقت التشغيل بيعمل **Component Scan**، ينشئ الـ **Beans**، ويحقنها (**DI**) في المكان الصح تلقائياً.

### 3. Code Example

```java
// 1. Loose Coupling Interface
public interface Engine {
    void start();
}

// 2. Spring Bean Implementation
@Component
public class PetrolEngine implements Engine {
    @Override
    public void start() {
        System.out.println("Petrol Engine started");
    }
}

// 3. Constructor Injection (Spring IoC wires Engine automatically)
@Component
public class Car {
    private final Engine engine; // Loose coupling: depends on interface, not PetrolEngine

    public Car(Engine engine) { // Spring injects the matching Bean here
        this.engine = engine;
    }

    public void drive() {
        engine.start();
    }
}
```

### 4. Diagram

```mermaid
flowchart LR
    subgraph Manual["Manual DI (Without Spring)"]
        M1["Developer writes new PetrolEngine()"] --> M2["Developer writes new Car(engine)"]
    end
    subgraph Spring["Spring IoC Container"]
        S1["Component Scan finds @Component"] --> S2["Creates PetrolEngine Bean"]
        S2 --> S3["Injects into Car Constructor"]
        S3 --> S4["Car Bean ready in ApplicationContext"]
    end
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** إن المرشح يقول "IoC و DI نفس الحاجة". الصح: **IoC** هو المبدأ العام (إعطاء التحكم للـ Framework)، و**DI** هو الأسلوب اللي Spring بيطبق بيه المبدأ ده.
- **اللي الانترفيور بيختبره:** هل فاهم الفرق بين `Composition` العادي، `Manual DI`، و`IoC Container`؟

> [!tip] Follow-up Questions
> - **Follow-up:** What happens when `SpringApplication.run()` starts? → Leads to [[#Q2 (Easy-Medium): ApplicationContext vs BeanFactory & Startup Flow]].
> - **Follow-up:** What if I have both `PetrolEngine` and `ElectricEngine` implementing `Engine`? → Leads to [[#Q4 (Medium): Resolving Multiple Bean Candidates (@Primary, @Qualifier, List Injection)]].

### 6. Source
- [[Intro & tightly & loosely coupled]]
- [[IOC Container]]
- [[8-Dependnecy Injection vs Composition]]

---

## Q2 (Easy-Medium): `ApplicationContext` vs `BeanFactory` & Startup Flow

> [!question] Interview Question
> **What is `ApplicationContext`, how does it differ from `BeanFactory`, and what happens internally from the moment you call `SpringApplication.run(...)` until beans are ready?**

### 1. Short Answer
`BeanFactory` is the basic Spring container that provides lazy bean instantiation and basic DI, while `ApplicationContext` extends `BeanFactory` with eager singleton initialization, AOP, internationalization, event publishing, and Spring Boot auto-configuration support. During startup, `ApplicationContext` scans packages, registers `BeanDefinition`s, instantiates singleton beans, injects dependencies, and runs initialization callbacks.

### 2. Detailed Explanation
لما بتشغل برنامج Spring Boot بـ `SpringApplication.run(Main.class, args)`، بيتنشأ `ApplicationContext` (زي `AnnotationConfigApplicationContext` في Core أو `AnnotationConfigServletWebServerApplicationContext` في الويب).

| Feature | `BeanFactory` | `ApplicationContext` |
|---|---|---|
| **Bean Loading** | **Lazy** (بيعمل الـ Bean لما تطلب `getBean()`) | **Eager** (بيعمل كل الـ Singletons وقت الـ Startup) |
| **Enterprise Features** | DI أساسي فقط | Events, i18n, AOP integration, Environment/Profiles |
| **Use Case** | أجهزة محدودة الذاكرة جداً | **الاختيار الافتراضي في كل مشاريع Spring / Spring Boot** |

ليه الـ **Eager Loading** في `ApplicationContext` ميزة؟ لأن لو فيه غلط في الـ Configuration أو Dependency ناقصة، التطبيق **يفشل فوراً وقت الـ Startup** بدل ما يضرب في وش اليوزر في الـ Production!

### 3. Code Example

```java
@SpringBootApplication
public class Main {
    public static void main(String[] args) {
        // Creates ApplicationContext, scans beans, wires DI, starts embedded server
        ApplicationContext context = SpringApplication.run(Main.class, args);

        Car car = context.getBean(Car.class);
        car.drive();

        // Inspect all registered beans in the container
        for (String beanName : context.getBeanDefinitionNames()) {
            System.out.println(beanName);
        }
    }
}
```

### 4. Diagram

```mermaid
sequenceDiagram
    participant Main as main()
    participant SB as SpringApplication
    participant AC as ApplicationContext
    participant Scan as ComponentScanner

    Main->>SB: SpringApplication.run(Main.class)
    SB->>AC: Create ApplicationContext
    AC->>Scan: Scan @SpringBootApplication package & subpackages
    Scan-->>AC: Register BeanDefinitions
    AC->>AC: Instantiate Eager Singletons & Inject Dependencies
    AC-->>Main: Container Ready (Beans + Embedded Server)
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** نسيان إن `ApplicationContext` بيرث من `BeanFactory`، أو الاعتقاد إن `ApplicationContext` بيعمل Lazy loading لكل الـ Beans (هو Eager للـ Singletons إلا لو حطيت `@Lazy`).
- **اللي الانترفيور بيختبره:** فهمك لـ **Fail-fast** behavior وقت الـ Startup.

> [!tip] Follow-up Questions
> - **Follow-up:** What happens to a bean's lifecycle inside `ApplicationContext` from instantiation to destruction? → Leads to [[#Q7 (Hard): Spring Bean Lifecycle & Post-Processors]].

### 6. Source
- [[AplicationContext]]
- [[Example on IOC & DI & ApplicationContext]]
- [[34-What happens internally when a Spring Boot application starts?]]

---

## Q3 (Medium): Constructor Injection vs Field Injection & Immutability

> [!question] Interview Question
> **Why does Spring recommend Constructor Injection (often paired with Lombok's `@RequiredArgsConstructor`) over `@Autowired` Field Injection? Connect this to Java Immutability, Thread Safety, and Unit Testing.**

### 1. Short Answer
Constructor Injection allows dependencies to be declared `private final`, guaranteeing immutability after construction and preventing `NullPointerException` in unit tests without starting the Spring container. Field injection uses reflection, hides dependencies, prevents `final` fields, and makes circular dependencies harder to spot until runtime.

### 2. Detailed Explanation
في الـ Services والـ Controllers بنشوف كتير:
`@RequiredArgsConstructor` + `private final CourseRepository courseRepository;`. ليه ده أفضل بكتير من `@Autowired private CourseRepository courseRepository;`؟

1. **Immutability (`final`)**: في Java، الـ `final` field لازم ياخد قيمته في الـ Constructor ومينفعش يتغير بعد كده. ده بيدي **Thread Safety** أحسن وبيضمن إن الـ Bean عمره ما يكون في حالة نص مكتملة (partially initialized).
2. **Unit Testing من غير Spring**: مع Constructor Injection تقدر تعمل `new CourseServiceImpl(mockRepo)` في JUnit مباشرة من غير Reflection أو Spring Context. مع Field Injection الـ field هيبقى `null` إلا لو استخدمت `@InjectMocks` أو Reflection.
3. **وضوح الـ Dependencies**: لو كلاس احتاج 8 dependencies في الـ Constructor، ده **Code Smell** بيقولك إن الكلاس ده بيعمل حاجات كتير ومحتاج يتقسم (Single Responsibility Principle). في Field Injection العيب ده بيستخبى!
4. **كشف الـ Circular Dependencies بدري**: مع Constructor Injection، لو `A` بيعتمد على `B` و`B` بيعتمد على `A`، التطبيق هيفشل فوراً وقت الـ Startup بـ `BeanCurrentlyInCreationException`.

> [!note] ملاحظة مهمة
> من أول **Spring 4.3**، لو الكلاس فيه **Constructor واحد فقط**، مش محتاج تكتب `@Autowired` فوقه — Spring بيحقنه تلقائياً. ولما تستخدم `@RequiredArgsConstructor` من Lombok، هو بيولد Constructor لكل الـ `final` fields.

### 3. Code Example

```java
// Recommended: Constructor Injection + final fields (Immutable & Testable)
@Service
@RequiredArgsConstructor
public class CourseServiceImpl implements CourseService {

    private final CourseRepository courseRepository;
    private final CourseMapper courseMapper;

    // Lombok generates:
    // public CourseServiceImpl(CourseRepository courseRepository, CourseMapper courseMapper) { ... }
}

// Anti-pattern: Field Injection
@Service
public class BadCourseService {
    @Autowired
    private CourseRepository courseRepository; // Cannot be final! Hard to instantiate with 'new' in tests.
}
```

### 4. Diagram

```mermaid
flowchart TD
    CI["Constructor Injection (final fields)"] --> A["Immutable & Thread-safe"]
    CI --> B["Easy Unit Testing via new Service(mock)"]
    CI --> C["Fails fast on Circular Dependency"]
    FI["Field Injection (@Autowired on field)"] --> D["Uses Reflection, cannot be final"]
    FI --> E["Needs Spring or @InjectMocks in tests"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** استخدام `@AllArgsConstructor` مع `@Value` أو fields ليها default values (Lombok هيطلبهم في الـ constructor وSpring مش هيلاقي ليهم Bean!). الصح استخدام `@RequiredArgsConstructor` عشان ياخد الـ `final` fields فقط.
- **اللي الانترفيور بيختبره:** ربطك بين **Java Core (`final`, Immutability)** و**Spring DI** و**Clean Architecture / Testability**.

### 6. Source
- [[34-Constructor injection => Immutable]]
- [[6-Transactional & @RequiredArgsConstructor]]
- [[101-Lombok Constructors in Spring Boot]]

---

## Q4 (Medium): Resolving Multiple Bean Candidates (`@Primary`, `@Qualifier`, `List` Injection)

> [!question] Interview Question
> **Suppose you have an `INotificationService` interface with two implementations (`EmailNotificationService` and `SmsNotificationService`), both annotated with `@Service`. What happens at startup when `NotificationManager` injects `INotificationService`, and what are the 4 ways to fix it?**

### 1. Short Answer
Spring throws ==🟡`NoUniqueBeanDefinitionException==` at startup because it finds two matching beans for `INotificationService` and doesn't know which one to inject. You can resolve this using `@Primary`, `@Qualifier("beanName")`, injecting a `List<INotificationService>` / `Map<String, INotificationService>`, or matching the parameter name to the bean name.

### 2. Detailed Explanation
لما Spring بيجي يحقن `INotificationService`، بيدور **By Type** الأول. لما يلاقي اتنين (`emailNotificationService` و `smsNotificationService`)، مش هيعرف يختار ويضرب `NoUniqueBeanDefinitionException`.

عشان نحل المشكلة دي عندنا 4 طرق (وممكن نجمع بين `@Primary` و`@Qualifier`):

| الحل | إزاي بيشتغل؟ | إمتى تستخدمه؟ |
|---|---|---|
| **1. `@Primary`** | بتحطه على الـ implementation الافتراضي (زي `ElectricEngine` أو `EmailNotificationService`) | لما يكون فيه **Default** واضح والباقي استثناءات |
| **2. `@Qualifier("name")`** | بتحدد اسم الـ Bean المطلوب عند نقطة الـ Injection (أولوية **أعلى** من `@Primary`) | لما كل Caller محتاج يختار implementation معين |
| **3. Custom Bean Name** | `@Service("emailService")` مع `@Qualifier("emailService")` | لتوضيح الاسم بدل الاعتماد على اسم الكلاس |
| **4. `List<INotificationService>`** | Spring بيحقن **كل** الـ implementations في `List` أو `Map<String, INotificationService>` | لما تكون عامل Strategy Pattern أو بتبعت إشعار على كل القنوات |

### 3. Code Example

```java
public interface INotificationService {
    void send(String msg);
}

@Service("emailService")
@Primary // Default choice if no @Qualifier is specified
public class EmailNotificationService implements INotificationService {
    public void send(String msg) { System.out.println("Email: " + msg); }
}

@Service("smsService")
public class SmsNotificationService implements INotificationService {
    public void send(String msg) { System.out.println("SMS: " + msg); }
}

@Component
public class NotificationManager {
    private final INotificationService smsService;
    private final List<INotificationService> allChannels;

    // @Qualifier overrides @Primary
    public NotificationManager(
            @Qualifier("smsService") INotificationService smsService,
            List<INotificationService> allChannels) {
        this.smsService = smsService;
        this.allChannels = allChannels;
    }
}
```

### 4. Diagram

```mermaid
flowchart TD
    Q["Inject INotificationService"] --> Check{"How many beans?"}
    Check -- "0 beans" --> E1["NoSuchBeanDefinitionException"]
    Check -- "1 bean" --> OK["Inject directly"]
    Check -- "2+ beans" --> QCheck{"@Qualifier present?"}
    QCheck -- "Yes" --> OKQ["Inject matching @Qualifier bean"]
    QCheck -- "No" --> PCheck{"@Primary present?"}
    PCheck -- "Yes" --> OKP["Inject @Primary bean"]
    PCheck -- "No" --> E2["NoUniqueBeanDefinitionException"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** إنك تحط `@Primary` على الـ 2 implementations (هيرجع يضرب نفس الـ Exception!)، أو متعرفش إن `@Qualifier` بيكسب `@Primary`.
- **اللي الانترفيور بيختبره:** معرفتك بترتيب الأولوية (`@Qualifier` > `@Primary`) واستخدام `List`/`Map` injection في الـ Strategy Pattern.

### 6. Source
- [[6-zNote]]
- [[102-@Qualifier & @Primary]]
- [[Example on IOC & DI & ApplicationContext]]

---

## Q5 (Medium): Bean Scopes & The Stateful Singleton Bug (Production Scenario)

> [!question] Interview Question
> **You have a production bug where User B sees User A's counter or temporary data in a Spring Boot service. Looking at the code, `Counter` is a `@Component` with a mutable `int count = 0` field injected into `TestService`. Why is this happening, and how do Bean Scopes (`singleton`, `prototype`, `request`, `session`) relate to thread safety?**

### 1. Short Answer
Spring Beans are **`singleton` by default** — meaning one single instance is shared across the entire `ApplicationContext` and all concurrent HTTP threads. Storing mutable state (`int count`) in a singleton bean causes race conditions and data leakage between users. You should keep beans **stateless**, or use `request`/`session` scope (with proxy) or local variables if state is truly needed.

### 2. Detailed Explanation
في Spring، أي Bean بتعمله بـ `@Component` أو `@Service` بيكون **Singleton** افتراضياً (نسخة واحدة فقط جوه الـ `ApplicationContext` كله).
وبما إن كل HTTP Request في Tomcat بيتنفذ على **Thread** مختلف، فكل الـ Threads بتدخل على **نفس الـ instance** بتاع `TestService` و`Counter`!

| Scope | كام instance بيتعمل؟ | إمتى تستخدمه؟ |
|---|---|---|
| **`singleton`** (Default) | نسخة واحدة لكل `ApplicationContext` | كل الـ Services, Repositories, Controllers (**Stateless**) |
| **`prototype`** | نسخة جديدة في كل مرة تطلب فيها Bean | Objects ليها state مؤقتة ومش بتتشارك |
| **`request`** | نسخة واحدة لكل HTTP Request | بيانات خاصة بالطلب الحالي (مثلاً Request Context / Trace ID) |
| **`session`** | نسخة واحدة لكل User HTTP Session | Shopping Cart في تطبيقات Stateful (نادر في REST/JWT) |

> [!warning] فخ مشهور جداً: Injecting a `prototype` bean into a `singleton` bean!
> لو `TestService` (Singleton) عمل `@Autowired` لـ `Counter` (Prototype)، هيفضل `Counter` يتعمله inject **مرة واحدة بس** وقت إنشاء `TestService`! يعني `Counter` فعلياً هيتصرف كأنه Singleton. عشان تحلها محتاج `ObjectProvider<Counter>` أو `@Scope(proxyMode = ScopedProxyMode.TARGET_CLASS)`.

### 3. Code Example

```java
// BUG: Stateful Singleton shared across all users/threads
@Component
public class Counter {
    private int count = 0; // Mutable shared state!
    public int increment() { return ++count; }
}

@Service
public class TestService {
    private final Counter counter; // Singleton -> User A gets 1, User B gets 2!

    public TestService(Counter counter) {
        this.counter = counter;
    }
}

// FIX 1 (Best): Make service stateless (use local variables or DB/Redis)
// FIX 2 (If prototype is needed inside singleton): Use ObjectProvider
@Service
@RequiredArgsConstructor
public class SafeService {
    private final ObjectProvider<Counter> counterProvider;

    public int process() {
        Counter freshCounter = counterProvider.getObject(); // New prototype instance per call
        return freshCounter.increment();
    }
}
```

### 4. Diagram

```mermaid
sequenceDiagram
    participant T1 as Thread 1 (User A)
    participant T2 as Thread 2 (User B)
    participant S as TestService (Singleton)
    participant C as Counter (Singleton: count=0)

    T1->>S: call increment()
    S->>C: ++count (returns 1)
    T2->>S: call increment()
    S->>C: ++count (returns 2 - Data Leak!)
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** الخلط بين **Spring Singleton** (instance واحدة لكل `ApplicationContext`) و**GoF Singleton Pattern** (instance واحدة لكل `ClassLoader`/JVM).
- **اللي الانترفيور بيختبره:** هل فاهم خطورة الـ **Mutable State** في الـ Singleton Beans وفخ حقن الـ Prototype جوه Singleton؟

### 6. Source
- [[Bean & Bean Scope]]

---

## Q6 (Medium-Hard): Circular Dependencies & `@Lazy`

> [!question] Interview Question
> **Your Spring Boot application fails to start with `BeanCurrentlyInCreationException` because `ServiceA` injects `ServiceB` and `ServiceB` injects `ServiceA`. Why does this happen, why doesn't changing one to `@Scope("prototype")` or `@Primary` fix it, and how do you solve it properly?**

### 1. Short Answer
Spring cannot finish constructing `ServiceA` because it needs `ServiceB`, which in turn needs `ServiceA` before it is fully constructed — creating a deadlock in the dependency graph. Using `@Primary` doesn't remove the cycle, and `prototype` still fails if injected eagerly at startup. The clean fix is **refactoring** (extracting a shared `ServiceC` or using Spring Events), while `@Lazy` on one injection point is a quick workaround that injects a proxy.

### 2. Detailed Explanation
في الـ Constructor Injection، Spring بيحتاج يكون معاه `B` جاهز عشان ينادي `new A(b)`، وفي نفس الوقت محتاج `A` جاهز عشان ينادي `new B(a)`. دي حلقة مفرغة!

**ليه الحلول التانية مبتنفعش؟**
- إزالة `@Autowired`؟ يبقى الـ dependency بقت `null` ومفيش injection أصلاً.
- `@Primary`؟ ده بيحل مشكلة تعدد الـ implementations، مش مشكلة الدوران.
- `@Scope("prototype")`؟ طول ما `A` (Singleton) بيطلب `B` في الـ constructor وقت الـ startup، الدوران لسه موجود.

**الحلول الصحيحة:**
1. **Workaround سريع (`@Lazy`)**: بتحط `@Lazy` على واحدة من الـ dependencies. Spring ساعتها مبيعملش الـ Bean الحقيقي فوراً، بيحقن مكانه **Proxy**، ولما تنادي عليه أول مرة يجيبه من الـ Container.
2. **الحل المعماري الصح (Refactoring)**: تسأل نفسك: ليه `A` و `B` محتاجين بعض؟ غالباً فيه logic مشترك يتنقل لـ `ServiceC`، أو واحد يبعت **Application Event** للتاني (`ApplicationEventPublisher`).

### 3. Code Example

```java
@Component
public class A {
    private final B b;

    // @Lazy tells Spring: inject a Proxy of B now, resolve real B on first method call
    public A(@Lazy B b) {
        this.b = b;
    }
}

@Component
public class B {
    private final A a;

    public B(A a) {
        this.a = a;
    }
}
```

### 4. Diagram

```mermaid
flowchart LR
    subgraph Broken["Circular Dependency (Crash)"]
        A1["Bean A"] -- "needs" --> B1["Bean B"]
        B1 -- "needs" --> A1
    end
    subgraph Fixed["Fixed with @Lazy"]
        A2["Bean A"] -- "receives Proxy" --> P["Proxy for B"]
        B2["Bean B"] -- "receives real A" --> A2
        P -. "resolves on first call" .-> B2
    end
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** إن المرشح يقول "هستخدم Field Injection عشان Spring بيحله" — ده كان زمان، لكن من **Spring Boot 2.6+** الـ Circular Dependencies **ممنوعة افتراضياً** حتى مع Field Injection (`spring.main.allow-circular-references=false`).
- **اللي الانترفيور بيختبره:** هل بتعالج العرض (`@Lazy`) ولا بتعالج السبب الجذري (Refactoring / Events)؟

### 6. Source
- [[NOTES]]

---

## Q7 (Hard): Spring Bean Lifecycle & `@PostConstruct` / `@PreDestroy`

> [!question] Interview Question
> **Walk me through the complete Spring Bean Lifecycle from instantiation to destruction. Where do `BeanPostProcessor`, `@PostConstruct`, `InitializingBean`, and Proxies (like `@Transactional` / `@Async`) fit in?**

### 1. Short Answer
Spring instantiates the bean (constructor), populates its dependencies (DI), passes it through `Aware` interfaces, runs `BeanPostProcessor.postProcessBeforeInitialization()`, executes `@PostConstruct` / `InitializingBean.afterPropertiesSet()`, and then runs `BeanPostProcessor.postProcessAfterInitialization()` — which is **where Spring creates AOP Proxies** (`@Transactional`, `@Cacheable`). On shutdown, `@PreDestroy` and `DisposableBean.destroy()` run.

### 2. Detailed Explanation
مهم جداً تفهم الترتيب ده لأن فيه أسئلة انترفيو تقيلة مبنية عليه:
1. **Instantiation**: Spring بينفذ الـ Constructor ويعمل الـ object في الـ Heap.
2. **Populate Properties (DI)**: بيحقن الـ dependencies (`@Autowired`, `@Value`).
3. **Aware Interfaces**: لو الـ Bean عامل implement لـ `BeanNameAware` أو `ApplicationContextAware`.
4. **`BeanPostProcessor` (Before Init)**: هنا بيشتغل مثلاً معالجة `@PostConstruct`.
5. **Initialization**:
   - `@PostConstruct` (الطريقة القياسية الموصى بيها)
   - `InitializingBean.afterPropertiesSet()`
   - `initMethod` في `@Bean(initMethod = "...")`
6. **`BeanPostProcessor` (After Init)**: **دي أهم خطوة!** هنا Spring بيعمل **Wrap للـ Bean جوه Proxy** (عشان `@Transactional`, `@Async`, `@Cacheable`, `@Validated`).
7. **Bean Ready in Context**: الـ Bean جاهز للاستخدام.
8. **Destruction** (لما التطبيق يقفل، للـ Singletons فقط): `@PreDestroy` → `DisposableBean.destroy()`.

> [!warning] فخ انترفيو خطير
> لو ناديت ميثود `@Transactional` جوه `@PostConstruct`، الـ Transaction **مش هتشتغل!** ليه؟ لأن الـ **Proxy بيتعمل في خطوة رقم 6 (`postProcessAfterInitialization`)**، يعني بعد ما `@PostConstruct` (خطوة 5) يخلص! وكمان لو الـ Bean scope بتاعه `prototype`، Spring **مش بينادي `@PreDestroy`** لأنه مبيتابعش الـ prototype بعد ما يسلمهولك.

### 3. Code Example

```java
@Component
public class CacheWarmupService {

    private final CourseRepository courseRepository;

    public CacheWarmupService(CourseRepository courseRepository) {
        this.courseRepository = courseRepository;
        // 1. Dependencies are injected, but @PostConstruct hasn't run yet
    }

    @PostConstruct
    public void init() {
        // 5. Runs AFTER DI, BEFORE AOP Proxy creation
        System.out.println("Bean initialized, count: " + courseRepository.count());
    }

    @PreDestroy
    public void cleanup() {
        // 8. Runs on graceful shutdown (Singleton only)
        System.out.println("Cleaning up resources...");
    }
}
```

### 4. Diagram

```mermaid
flowchart TD
    S1["1. Constructor (Instantiation)"] --> S2["2. Dependency Injection"]
    S2 --> S3["3. Aware Interfaces"]
    S3 --> S4["4. BPP: postProcessBeforeInitialization"]
    S4 --> S5["5. @PostConstruct / afterPropertiesSet"]
    S5 --> S6["6. BPP: postProcessAfterInitialization (AOP Proxies Created!)"]
    S6 --> S7["7. Bean Ready"]
    S7 --> S8["8. @PreDestroy (Shutdown - Singleton only)"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** محاولة استخدام `@Value` أو dependency جوه الـ Constructor لو كانت field-injected (بتكون `null` في الـ Constructor، وبتبقى جاهزة في `@PostConstruct`).
- **اللي الانترفيور بيختبره:** معرفتك إن الـ **AOP Proxy** بيتولد **بعد** `@PostConstruct`.

### 6. Source
- [[28-Bean Lifecycle]]
- [[Beans]]

---

## Q8 (Hard): Spring Proxies — JDK Dynamic Proxy vs CGLIB

> [!question] Interview Question
> **How does Spring create proxies under the hood? When does Spring Boot use JDK Dynamic Proxy vs CGLIB, and why can't `final` classes/methods or `private` methods be proxied by CGLIB?**

### 1. Short Answer
Spring uses **JDK Dynamic Proxy** (interface-based, via `java.lang.reflect.Proxy`) or **CGLIB** (subclass-based bytecode generation). **Spring Boot 2+ defaults to CGLIB** (`proxyTargetClass = true`) even when interfaces exist. Because CGLIB works by **subclassing** your target class at runtime, `final` classes cannot be inherited and `final`/`private` methods cannot be overridden, so Spring annotations like `@Transactional` or `@Cacheable` silently fail on them.

### 2. Detailed Explanation
Spring بيستخدم الـ **Proxy Pattern** عشان يضيف سلوك حوالين الميثود بتاعتك (زي فتح Transaction، أو Check الـ Cache، أو `@PreAuthorize`) من غير ما يلمس الكود الأصلي.

| النوع | إزاي بيشتغل؟ | شروطه / قيوده |
|---|---|---|
| **JDK Dynamic Proxy** | بيعمل كلاس جديد في الـ Runtime يعمل `implements` لنفس الـ **Interface** | لازم الكلاس يكون ليه Interface، وبيغلف الـ interface methods فقط |
| **CGLIB Proxy** (Default in Spring Boot) | بيعمل **Subclass** يرث من الكلاس بتاعك (`class CourseService$$SpringCGLIB extends CourseService`) | مينفعش الكلاس يكون `final`، والميثود لازم متكونش `final` أو `private` عشان يعملها `override` |

> [!tip] ربط بـ Java Core
> فاكر في Java Core لما قولنا إن `final` class مينفعش يتعمله `extends` و`final`/`private` method مينفعش يتعملها `override`؟ ده بالظبط السبب إن CGLIB بيفشل معاهم!

### 3. Code Example

```java
@Service
public class OrderService {

    // Works: public non-final method -> CGLIB overrides it in subclass proxy
    @Transactional
    public void placeOrder() {
        // Proxy opens transaction -> calls super.placeOrder() -> commits
    }

    // TRAP: private or final method -> CGLIB CANNOT override it!
    // @Transactional here is silently ignored!
    @Transactional
    public final void finalMethodTrap() { }
}
```

### 4. Diagram

```mermaid
classDiagram
    class OrderService {
        +placeOrder()
    }
    class OrderService_CGLIB_Proxy {
        -OrderService target
        +placeOrder()
    }
    OrderService <|-- OrderService_CGLIB_Proxy : "extends (CGLIB)"
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** الاعتقاد إن Spring Boot لسه بيستخدم JDK Dynamic Proxy كـ default (من Spring Boot 2.0 والافتراضي هو CGLIB).
- **اللي الانترفيور بيختبره:** الربط بين **Java OOP (`extends`, `override`, `final`, `private`)** وبين **Spring AOP Proxies**.

> [!tip] Follow-up Questions
> - **Follow-up:** What happens when `placeOrder()` calls another `@Transactional` method inside the same `OrderService`? → See `04_Spring_Data_JPA_Transactions.md` (Self-invocation).

### 6. Source
- [[18-Spring proxy]]

---

## Q9 (Medium): Java Core Connected to Spring — `record`, `Optional`, and `equals()`/`hashCode()`

> [!question] Interview Question
> **How do modern Java Core features like `record`, `Optional`, and proper `equals()`/`hashCode()` directly prevent bugs in Spring Boot DTOs, Repositories, and JPA Entities?**

### 1. Short Answer
Java `record`s provide concise, immutable DTOs (`PageResponse<T>`, `LessonResponse`) with auto-generated getters, `equals`, and `hashCode`. `Optional<T>` prevents `NullPointerException` in Spring Data repositories by forcing callers to handle missing records explicitly via `.orElseThrow()`. Proper `equals()`/`hashCode()` is critical when storing JPA entities in `Set`s or `HashMap`s across persistence contexts.

### 2. Detailed Explanation
في مشاريع Spring الحقيقية، الـ Java Core مش مجرد أسئلة نظرية — بيأثر مباشرة على جودة الكود:

1. **`record` للـ DTOs**: بدل ما تكتب كلاس DTO طويل بـ getters و`equals` و`hashCode`، بتعمل `public record LessonResponse(Long id, String title) {}`. هو **Immutable** (`final` fields)، وJackson بيعرف يعمل له Serialize/Deserialize لـ JSON عادي جداً.
   - *تحذير:* **إياك** تستخدم `record` كـ `@Entity` في JPA! لأن JPA/Hibernate بيحتاج No-arg Constructor وMutable fields (عشان الـ Proxy والـ Dirty Checking).
2. **`Optional<T>` في Repositories**: ميثود زي `findById(id)` أو `findByEmail(email)` بترجع `Optional<User>`. أكبر غلطة إنك تنادي `.get()` مباشرة (بترمي `NoSuchElementException` لو فاضي). الصح دايماً `.orElseThrow(() -> new ResourceNotFoundException(...))`.
3. **`equals()` و `hashCode()`**: في `HashMap` أو `HashSet`، لو كائنين متساويين بـ `.equals()` لازم يرجعوا نفس `hashCode()`. في JPA، لو معملتش override ليهم صح (خصوصاً مع `Set<Role>` أو `Set<Lesson>` لتجنب `MultipleBagFetchException`)، الـ `Set` ممكن يكرر عناصر أو يضيعها بعد الـ `save()`.

### 3. Code Example

```java
// 1. Java Record as immutable Response DTO (with Bean Validation)
public record CourseResponse(Long id, String title, BigDecimal price) {}

// 2. Repository returning Optional (never call .get() blindly!)
public interface CourseRepository extends JpaRepository<Course, Long> {
    Optional<Course> findByTitleIgnoreCase(String title);
}

// 3. Service using Optional + Streams cleanly
public CourseResponse getCourseByTitle(String title) {
    return courseRepository.findByTitleIgnoreCase(title)
            .map(courseMapper::toResponse)
            .orElseThrow(() -> new ResourceNotFoundException("Course not found: " + title));
}
```

### 4. Diagram

```mermaid
flowchart LR
    Repo["courseRepository.findByTitle()"] --> Opt{"Optional<Course>"}
    Opt -- "Present" --> Map[".map(courseMapper::toResponse)"]
    Map --> Res["CourseResponse (Java record)"]
    Opt -- "Empty" --> Err[".orElseThrow(ResourceNotFoundException)"]
    Err --> Advice["@RestControllerAdvice -> 404"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** استخدام `@Data` من Lombok على `@Entity` (بيعمل `equals`/`hashCode` بكل الـ fields بما فيها الـ Lazy collections، وده ممكن يعمل `LazyInitializationException` أو يكسر الـ `HashSet` لما الـ `id` يتغير من `null` لرقم بعد `save()`).
- **اللي الانترفيور بيختبره:** هل بتعرف توظف **Java Core** صح جوه **Spring Boot** وتفهم القيود بتاعتهم مع بعض؟

### 6. Source
- [[7-records]]
- [[10-Optional Class]]
- [[13-Optional]]
- [[70-HashCode() and equals()]]
- [[1-N1]]
