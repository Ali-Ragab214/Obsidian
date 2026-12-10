# 02 — Spring Boot, AutoConfiguration, Starters & Configuration

> [!tip] إزاي تذاكر الملف ده؟
> الملف ده بيركز على **Spring Boot internals**: إزاي `@SpringBootApplication` بيشتغل من جوه، إزاي **AutoConfiguration** و**Starters** بيشتغلوا، إزاي تدير الـ **Configs / Profiles / Environment Variables** في الـ Production، وأخيراً **Actuator**.

---

## Q1 (Easy): Traditional Spring Framework vs Spring Boot (Starters, Convention & AutoConfig)

> [!question] Interview Question
> **What problems did Spring Boot solve compared to traditional Spring Framework? Explain how Starter Dependencies, Convention over Configuration, and AutoConfiguration work together.**

### 1. Short Answer
Traditional Spring required manual XML/Java configuration for `DispatcherServlet`, DataSources, Jackson, and Tomcat, plus manually matching compatible library versions in `pom.xml`. Spring Boot solves this through **Starters** (curated compatible dependencies), **Convention over Configuration** (sensible defaults like `src/main/resources/application.properties` and port `8080`), and **AutoConfiguration** (automatically creating beans based on classpath libraries and properties).

### 2. Detailed Explanation
زمان قبل Spring Boot، عشان تعمل مشروع ويب بسيط في Spring كنت بتعاني من 3 مشاكل:
1. **Dependency Hell**: تضيف `spring-webmvc` و`jackson` و`hibernate` و`tomcat` في `pom.xml` وتقعد تحل تعارض الإصدارات بنفسك.
2. **Boilerplate Configuration**: تكتب XML أو Java Config عشان تعرف `DispatcherServlet` و`ViewResolver` و`EntityManagerFactory`.
3. **Deployment**: تعمل WAR file وترفعه على Tomcat خارجي.

Spring Boot حل ده بـ 3 أعمدة بتشتغل مع بعض:
- **Starter Dependencies**: حزم جاهزة زي `spring-boot-starter-web` بتجيب كل المكتبات المتوافقة مع بعض (Tomcat + Spring MVC + Jackson + Validation).
- **Convention over Configuration**: افتراضات ذكية جاهزة (مثلاً أي `@RestController` جوه نفس package الـ Main class يتسجل، والـ port الافتراضي `8080`، والملف الافتراضي `application.properties`).
- **AutoConfiguration**: لما يلاقي `spring-boot-starter-data-jpa` + `postgresql` driver في الـ Classpath، بيجهزلك `DataSource` و`EntityManagerFactory` و`TransactionManager` لوحده!

### 3. Code Example

```xml
<!-- Instead of 10+ manual dependencies with version conflicts, one Starter brings compatible versions -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

```properties
# Convention over Configuration: just provide connection details, Spring Boot wires DataSource & JPA
spring.datasource.url=jdbc:postgresql://localhost:5432/skillhub
spring.datasource.username=${DB_USER:postgres}
spring.datasource.password=${DB_PASS:secret}
```

### 4. Diagram

```mermaid
flowchart LR
    Starter["Starter Dependency (e.g., starter-web)"] --> Classpath["Brings Tomcat + MVC + Jackson to Classpath"]
    Classpath --> AutoConfig["AutoConfiguration detects classes"]
    Props["application.properties / Convention"] --> AutoConfig
    AutoConfig --> Beans["Registers DispatcherServlet, Tomcat, DataSource Beans"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** إن المرشح يقول "Spring Boot هو بديل لـ Spring Framework". الصح: Spring Boot مبني **فوق** Spring Framework وبيسهل إعداده وتشغيله، مش بديل ليه.
- **اللي الانترفيور بيختبره:** فهم العلاقة التكاملية بين الـ Starters والـ AutoConfiguration.

> [!tip] Follow-up Questions
> - **Follow-up:** How does `@SpringBootApplication` actually trigger AutoConfiguration and Component Scanning? → Leads to [[#Q2 (Medium): @SpringBootApplication & Package Scanning Trap]].

### 6. Source
- [[1-What is Spring Boot]]
- [[2-Auto Configuration Concept]]
- [[3-Convention Over Configuration]]
- [[4-Starter Dependencies]]
- [[5=1+2+3+4]]
- [[16-What did Spring Boot add compared to traditional Spring and what it added?]]

---

## Q2 (Medium): `@SpringBootApplication` & The Package Scanning Trap

> [!question] Interview Question
> **What 3 annotations does `@SpringBootApplication` combine? And what happens if you remove `@SpringBootApplication` from your Main class, or place a `@RestController` in a package outside the Main class's package?**

### 1. Short Answer
`@SpringBootApplication` combines **`@SpringBootConfiguration`** (a `@Configuration` variant), **`@EnableAutoConfiguration`**, and **`@ComponentScan`**. If you remove it, `SpringApplication.run()` will start an empty context with no component scanning, no auto-configuration, and no embedded Tomcat server. If a controller is placed outside the Main class's package hierarchy, `@ComponentScan` won't find it unless explicitly configured, resulting in `404 Not Found`.

### 2. Detailed Explanation
الـ `@SpringBootApplication` مش annotation واحدة، دي اختصار لـ 3 annotations مهمين:
1. **`@SpringBootConfiguration`** (مبنية على `@Configuration`): بتخلي الـ Main class نفسه مصدر لتعريف `@Bean`s.
2. **`@EnableAutoConfiguration`**: بتفعل آلية الـ AutoConfiguration اللي بتقرأ الإعدادات التلقائية من الـ Starters.
3. **`@ComponentScan`**: بتعمل مسح (Scan) للـ **package اللي فيها الـ Main class وكل الـ sub-packages اللي تحته**.

**سيناريو عملي:**
لو الـ Main class موجود في `com.skillhub.app.SkillHubApplication`، وأنت حطيت `CourseController` في `com.skillhub.other` (خارج `com.skillhub.app`)، Spring **مش هيشوفه** وأي request لـ `/api/v1/courses` هيرجع `404`!

### 3. Code Example

```java
package com.app; // Scans com.app and com.app.* (e.g., com.app.controller, com.app.service)

@SpringBootApplication
public class MyApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}
```

### 4. Diagram

```mermaid
flowchart TD
    SBA["@SpringBootApplication"] --> C1["@SpringBootConfiguration (@Configuration)"]
    SBA --> C2["@EnableAutoConfiguration"]
    SBA --> C3["@ComponentScan (Base Package: com.app.*)"]
    C3 --> Found["com.app.controller.CourseController -> Registered"]
    C3 -. "Misses!" .-> Missed["com.other.ExternalController -> 404 Not Found"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** وضع الـ Main class جوه sub-package زي `com.app.config` بدل الـ root package `com.app`، فبالتالي `@ComponentScan` ميشوفش `com.app.controller` ولا `com.app.service`!
- **اللي الانترفيور بيختبره:** هل فاهم إن الـ Main class مكانه في الـ root package مهم جداً عشان `@ComponentScan`؟

> [!tip] Follow-up Questions
> - **Follow-up:** How does `@EnableAutoConfiguration` decide *which* beans to create and *when* to back off if I define my own bean? → Leads to [[#Q3 (Medium-Hard): How AutoConfiguration Works Internally (@Conditional*)]].

### 6. Source
- [[7-Main Class]]
- [[24-what will happen if we removed @SpringBootApplication from Main class]]

---

## Q3 (Medium-Hard): How AutoConfiguration Works Internally (`@Conditional*`)

> [!info] Not in your notes: added to complete the topic
> الجزء الخاص بـ `@Conditional*` annotations وملف `AutoConfiguration.imports` مضاف لاستكمال شرح آلية الـ AutoConfiguration من جوه. راجع [[99_Gaps_And_Additions#1. Spring Boot AutoConfiguration Internals (@Conditional*)]] للشرح المفصل.

> [!question] Interview Question
> **How does Spring Boot AutoConfiguration know which beans to create, and what happens if you define your own `DataSource` or `ObjectMapper` bean? Explain `@ConditionalOnClass` and `@ConditionalOnMissingBean`.**

### 1. Short Answer
`@EnableAutoConfiguration` reads auto-configuration classes from `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`. Each class uses `@Conditional*` annotations: **`@ConditionalOnClass`** checks if a library is on the classpath, **`@ConditionalOnProperty`** checks `application.properties`, and **`@ConditionalOnMissingBean`** ensures Spring Boot backs off if you already defined your own custom bean.

### 2. Detailed Explanation
الناس أحياناً بتفتكر إن AutoConfiguration ده سحر، لكنه ببساطة شوية `@Configuration` classes مكتوبة جوه Spring Boot عليها شروط (`@Conditional*`):
1. **`@ConditionalOnClass(DataSource.class)`**: هل مكتبة JDBC/DataSource موجودة في الـ Classpath؟ لو لأ، تجاهل الكلاس ده تماماً.
2. **`@ConditionalOnMissingBean(DataSource.class)`**: هل المبرمج عمل Bean من نوع `DataSource` بنفسه؟ لو **أيوه**، Spring Boot **يتراجع (backs off)** ويسيب الـ Bean بتاعك يشتغل. لو **لأ**، Spring Boot يعمل الـ Default `HikariDataSource`.
3. **`@ConditionalOnProperty(name = "spring.cache.type", ...)`**: تفعيل أو تعطيل ميزة بناءً على قيمة في `application.properties`.

### 3. Code Example

```java
// Simplified conceptual view of how Spring Boot writes AutoConfiguration internally
@AutoConfiguration
@ConditionalOnClass(DataSource.class)
public class CustomDataSourceAutoConfig {

    @Bean
    @ConditionalOnMissingBean // Backs off if you define your own @Bean DataSource!
    public DataSource dataSource() {
        return DataSourceBuilder.create().build();
    }
}
```

### 4. Diagram

```mermaid
flowchart TD
    Start["AutoConfiguration Class Loaded"] --> C1{"@ConditionalOnClass present?"}
    C1 -- "No" --> Skip["Skip AutoConfiguration"]
    C1 -- "Yes" --> C2{"@ConditionalOnMissingBean: User defined bean?"}
    C2 -- "Yes" --> UserBean["Back off -> Use User's Custom Bean"]
    C2 -- "No" --> DefaultBean["Create Spring Boot Default Bean"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** إن المبرمج يخاف يعرف `@Bean` مخصص (زي `ObjectMapper` أو `SecurityFilterChain`) عشان ميعملش تعارض مع Spring Boot. الحقيقة إن `@ConditionalOnMissingBean` معمول مخصوص عشان تعريفك يبدل الـ Default بأمان.
- **اللي الانترفيور بيختبره:** هل فاهم إن AutoConfiguration مبني على `@Conditional*` مش سحر؟

### 6. Source
- [[2-Auto Configuration Concept]]
- [[99_Gaps_And_Additions#1. Spring Boot AutoConfiguration Internals (@Conditional*)]]

---

## Q4 (Easy-Medium): Embedded Servers (`Tomcat` vs `Jetty` vs `Undertow`)

> [!question] Interview Question
> **Why does Spring Boot use an Embedded Server by default instead of deploying a WAR file to an external server? How do you switch from Tomcat to Undertow or Jetty, and how do you change the default port?**

### 1. Short Answer
Spring Boot embeds the servlet container (**Tomcat** by default) inside the executable JAR so the app is self-contained, cloud/Docker-ready, and runs with a simple `java -jar app.jar`. To switch to Undertow or Jetty, you exclude `spring-boot-starter-tomcat` from `spring-boot-starter-web` and add `spring-boot-starter-undertow` or `jetty`. The port is changed via `server.port` in `application.properties` or an environment variable (`${PORT:8080}`).

### 2. Detailed Explanation
في الـ Deployment التقليدي، كنت بتبني ملف `.war` وترفعه على Tomcat متسطب على السيرفر، وأي مشكلة في إعدادات الـ Tomcat ده كانت بتبوظ التطبيق.
مع **Embedded Server**:
- السيرفر (Tomcat افتراضياً) بيبقى مجرد dependency جوه ملف الـ `.jar` بتاعك.
- لما تشغل `SpringApplication.run()`، Spring Boot بيقوم الـ Tomcat على port `8080` ويربطه بـ `DispatcherServlet`.
- ده بيخلي الـ **Docker** والـ Microservices أسهل بكتير لأن كل خدمة شايلة السيرفر بتاعها معاها.

### 3. Code Example

```xml
<!-- Switching from Tomcat to Undertow in pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-undertow</artifactId>
</dependency>
```

### 4. Diagram

```mermaid
flowchart LR
    Traditional["Traditional WAR: App WAR -> Deployed into External Tomcat"]
    Embedded["Spring Boot JAR: java -jar app.jar -> Starts Embedded Tomcat inside JVM"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** نسيان عمل `<exclusion>` لـ `spring-boot-starter-tomcat` لما تضيف Jetty أو Undertow.
- **اللي الانترفيور بيختبره:** فهمك لآلية تشغيل الـ Fat JAR والـ Embedded Servlet Container.

### 6. Source
- [[8-Embeded Server]]

---

## Q5 (Medium): `application.properties` vs `application.yml`, `@Value` vs `@ConfigurationProperties`, & Environment Variables

> [!question] Interview Question
> **Compare `application.properties` vs `application.yml` (including precedence) and `@Value` vs `@ConfigurationProperties`. In production, why should secrets like `JWT_SECRET` and `DB_PASS` come from Environment Variables rather than being committed to Git?**

### 1. Short Answer
`.properties` uses flat `key=value` pairs while `.yml` uses hierarchical indentation (less repetition, supports lists and multi-profile documents). If both exist in the same location, `application.properties` overrides `application.yml` in Spring Boot's property precedence (note: external OS Environment Variables override both!). `@Value` injects single values, whereas `@ConfigurationProperties` binds a whole prefix into a type-safe, validated POJO/record. Secrets must live in Environment Variables (`${JWT_SECRET}`) so credentials are never leaked in Git and can change per environment without rebuilding the JAR.

### 2. Detailed Explanation
عندنا نقطتين مهمين هنا:

**أولاً: `@Value` vs `@ConfigurationProperties`**

| Feature | `@Value("${app.name}")` | `@ConfigurationProperties(prefix = "app")` |
|---|---|---|
| **الاستخدام** | قيمة واحدة بسيطة | مجموعة إعدادات مترابطة في كلاس واحد |
| **Type Safety & Validation** | ضعيف (مفيش `@Validated` مباشر على الكل) | قوي جداً (تقدر تحط `@Validated` و`@NotBlank` على الـ fields) |
| **Relaxed Binding** | لا (`app.jwt-secret` غير `app.jwtSecret`) | أيوه (`APP_JWT_SECRET` يربط مع `app.jwtSecret` تلقائياً!) |

**ثانياً: Environment Variables & Security**
مينفعش تكتب `spring.datasource.password=1234` أو `jwt.secret=mySecret` في ملفات المشروع اللي بتترفع على GitHub. الصح تستخدم placeholders زي `${DB_PASS:local_default}` أو تخلي Spring Boot يقرأ الـ Environment Variables مباشرة.

> [!warning] تصحيح مهم في الأولوية (Precedence)
> في Spring Boot 2.4+، لو عندك `application.properties` و`application.yml` في نفس المجلد، **`application.properties` هو اللي ليه أولوية أعلى ويكسب**. والـ **OS Environment Variables** و**Command-line arguments** (`--server.port=9090`) ليهم أولوية **أعلى من الاتنين**!

### 3. Code Example

```yaml
# application.yml
server:
  port: ${PORT:8080}

app:
  name: ${APP_NAME:SkillHub}
  jwt-secret: ${JWT_SECRET} # Must be provided by Environment Variable in prod
```

```java
@ConfigurationProperties(prefix = "app")
@Validated
public record AppProperties(
        @NotBlank String name,
        @NotBlank String jwtSecret
) {}
```

### 4. Diagram

```mermaid
flowchart BT
    P1["1. application.yml (lowest among these)"] --> P2["2. application.properties"]
    P2 --> P3["3. Profile-specific (application-prod.yml)"]
    P3 --> P4["4. OS Environment Variables (DB_PASS, JWT_SECRET)"]
    P4 --> P5["5. Command Line Args (--server.port=9090) (Highest)"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** نسيان `@ConfigurationPropertiesScan` أو `@EnableConfigurationProperties` عند استخدام `@ConfigurationProperties` على `record` أو كلاس معلهوش `@Component`.
- **اللي الانترفيور بيختبره:** هل بتعرف تفصل الـ Secrets عن الكود (12-Factor App) وتختار `@ConfigurationProperties` للـ configs الكبيرة؟

> [!tip] Follow-up Questions
> - **Follow-up:** How do you manage completely different configurations for `dev`, `test`, and `prod`? → Leads to [[#Q6 (Medium): Spring Boot Profiles (@Profile & Multi-Environment Config)]].

### 6. Source
- [[9-Configs & properties]]
- [[10-Environment Variables]]

---

## Q6 (Medium): Spring Boot Profiles (`@Profile` & Multi-Environment Config)

> [!info] Not in your notes: added to complete the topic
> موضوع Spring Profiles اتذكر سريعاً في `spring.profiles.active=${ENV:dev}`، وهنا شرحه الكامل للانترفيو. راجع [[99_Gaps_And_Additions#2. Spring Boot Profiles (@Profile)]].

> [!question] Interview Question
> **How do Spring Boot Profiles work? How can you load different Beans (e.g., a Mock Email Sender in `dev` vs an SMTP Email Sender in `prod`) and different database configs per environment?**

### 1. Short Answer
Spring Profiles segregate parts of your application configuration so they are active only in specific environments (`dev`, `test`, `prod`). You create profile-specific files (`application-dev.yml`, `application-prod.yml`), annotate conditional beans with `@Profile("dev")` / `@Profile("prod")`, and activate the profile via `SPRING_PROFILES_ACTIVE=prod` or `--spring.profiles.active=prod`.

### 2. Detailed Explanation
في المشاريع الحقيقية، في بيئة الـ `dev` ممكن تشغل `ddl-auto=update` وتطبع الـ SQL في الـ Console، وتبعت الإيميلات في الـ Console بدل SMTP حقيقي. أما في `prod`، لازم `ddl-auto=validate` مع Flyway وSMTP حقيقي.

بتعمل ده بطريقتين متكاملتين:
1. **ملفات الإعدادات**: `application.yml` للإعدادات المشتركة، و`application-dev.yml` و`application-prod.yml` للإعدادات الخاصة بكل بيئة.
2. **`@Profile` على الـ Beans**: تحط `@Profile("dev")` على `MockEmailService` و`@Profile("prod")` (أو `@Profile("!dev")`) على `SmtpEmailService`.

### 3. Code Example

```java
public interface EmailService {
    void send(String to, String body);
}

@Service
@Profile("dev")
public class ConsoleEmailService implements EmailService {
    public void send(String to, String body) {
        System.out.println("[DEV] Email to " + to + ": " + body);
    }
}

@Service
@Profile("prod")
public class SmtpEmailService implements EmailService {
    public void send(String to, String body) {
        // Real SMTP integration
    }
}
```

### 4. Diagram

```mermaid
flowchart TD
    Env["SPRING_PROFILES_ACTIVE=prod"] --> Config["Loads application.yml + application-prod.yml"]
    Env --> Beans{"@Profile Filter"}
    Beans -- "prod" --> ProdBean["SmtpEmailService Created"]
    Beans -- "dev (skipped)" --> DevBean["ConsoleEmailService Ignored"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** نسيان إن `application.yml` الأساسي دايماً بيتحمل الأول، وبعدين `application-{profile}.yml` بيعمل override على القيم المشتركة فقط.
- **اللي الانترفيور بيختبره:** قدرتك على إدارة بيئات متعددة (`dev`/`staging`/`prod`) بدون تغيير سطر كود واحد.

### 6. Source
- [[10-Environment Variables]]
- [[99_Gaps_And_Additions#2. Spring Boot Profiles (@Profile)]]

---

## Q7 (Medium-Hard): Spring Boot Actuator & Production Monitoring

> [!info] Not in your notes: added to complete the topic
> موضوع Spring Boot Actuator اتذكر فقط في قائمة الـ Starters (`spring-boot-starter-actuator`). راجع [[99_Gaps_And_Additions#3. Spring Boot Actuator & Health Probes]].

> [!question] Interview Question
> **Your DevOps team asks for a health check endpoint for Kubernetes Liveness/Readiness probes and Prometheus metrics for your Spring Boot API. How does Spring Boot Actuator provide this, and what security precautions must you take?**

### 1. Short Answer
Adding `spring-boot-starter-actuator` exposes production-ready management endpoints such as `/actuator/health` (including Kubernetes `/actuator/health/liveness` and `/readiness`), `/actuator/metrics`, and `/actuator/prometheus`. By default, only `/health` is exposed over HTTP; you selectively expose others via `management.endpoints.web.exposure.include` and secure sensitive endpoints (`/env`, `/beans`, `/heapdump`) in `SecurityConfig` so internal configs aren't leaked.

### 2. Detailed Explanation
في الـ Production، إزاي Kubernetes أو Load Balancer يعرف إن التطبيق بتاعك شغال وقادر يستقبل ترافيك؟ عن طريق **Spring Boot Actuator**:
- **`/actuator/health`**: بيفحص حالة التطبيق وحالة الـ DB وRedis (بيرجع `UP` أو `DOWN`).
- **Liveness vs Readiness**:
  - **Liveness**: هل الـ JVM لسه صاحي ولا حصل deadlock ومحتاج Restart؟
  - **Readiness**: هل التطبيق جاهز يستقبل requests (الـ DB وRedis متوصلين) ولا لسه بيعمل warmup؟
- **Security**: أخطر غلطة إنك تفتح `management.endpoints.web.exposure.include=*` وتسيبه `permitAll()` في `SecurityConfig`! ده بيكشف الـ `/actuator/env` والـ `/actuator/beans` للناس كلها. لازم تفتح `/actuator/health` فقط للـ probes وتقفل الباقي بـ `ADMIN` role أو internal port.

### 3. Code Example

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: when_authorized
      probes:
        enabled: true # Enables /actuator/health/liveness and /readiness
```

### 4. Diagram

```mermaid
flowchart LR
    K8s["Kubernetes / Load Balancer"] --> Health["GET /actuator/health/readiness"]
    Health --> DB["Checks DB Connection"]
    Health --> Redis["Checks Redis Connection"]
    DB & Redis --> Status["Returns 200 UP or 503 DOWN"]
```

### 5. Common Mistakes / What the Interviewer Is Really Testing
- **الغلطة الشائعة:** فتح `*` في الـ `exposure.include` من غير تأمينه في `SecurityFilterChain`.
- **اللي الانترفيور بيختبره:** جاهزيتك للـ Production والـ Cloud/Kubernetes والوعي الأمني.

### 6. Source
- [[4-Starter Dependencies]]
- [[99_Gaps_And_Additions#3. Spring Boot Actuator & Health Probes]]
