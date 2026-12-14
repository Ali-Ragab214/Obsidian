بص يا علي، الموضوع ده من الأسئلة المهمة في Spring Boot، لأنه بيختبر فهمك لطريقة عمل الـ **IoC Container وDependency Injection وBean Lifecycle**، مش مجرد إنك حافظ إن `@Lazy` بتحل المشكلة.

خلينا نفهم المشكلة من الصفر، وبعدها نشوف Spring بيتصرف إزاي، وليه بعض الحلول بتفشل، وإمتى نستخدم كل حل.

# **Topic: Circular Dependencies in Spring & @Lazy**

## **1. يعني إيه Circular Dependency؟**

خلينا نفترض إن عندنا اتنين Services في مشروع Spring Boot:

- `OrderService`: مسؤول عن عمليات الـ Orders.
    
- `PaymentService`: مسؤول عن عمليات الدفع.
    

ولسبب ما، كل واحد محتاج يستخدم التاني.

**Dependency Graph**

Circular Dependency

الكود:

```
@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

```
@Service
public class PaymentService {

    private final OrderService orderService;

    public PaymentService(OrderService orderService) {
        this.orderService = orderService;
    }
}
```

إيه اللي حصل هنا؟

`OrderService` محتاج `PaymentService` عشان يتبني.

وفي نفس الوقت `PaymentService` محتاج `OrderService` عشان يتبني.

وده اسمه Circular Dependency.

## **2. ليه Spring مش قادر يعمل Application Startup؟**

عشان نفهم المشكلة لازم نعرف إن Spring Container مسؤول عن إنشاء الـ Beans وإدارة الـ Dependencies بينهم.

خلينا نمشي مع بعض في خطوات الـ Constructor Injection.

**Step 1:** Spring يبدأ ينشئ `OrderService`.

```
new OrderService(paymentService);
```

لكن قبل ما ينفذ الـ Constructor، لازم يكون عنده `PaymentService` جاهز.

**Step 2:** يبدأ ينشئ `PaymentService`.

```
new PaymentService(orderService);
```

لكن محتاج `OrderService` جاهز!

**Step 3:** يرجع يطلب `OrderService`، اللي لسه Spring بيحاول ينشئه أصلاً.

وهنا المشكلة.

**Bean Creation Sequence**

1. **Spring starts creating OrderService**
    
    Waiting
    
    محتاج PaymentService.
    
2. **Spring starts creating PaymentService**
    
    Waiting
    
    محتاج OrderService.
    
3. **PaymentService requests OrderService**
    
    لكن OrderService لسه مش مكتمل الإنشاء.
    
4. **BeanCurrentlyInCreationException**
    
    Spring اكتشف إن فيه Dependency Cycle مش قادر يحلها.
    

خلي بالك من نقطة مهمة:

المشكلة مش إن Spring مش عارف ينشئ الـ Objects بشكل عام، المشكلة إن كل Constructor محتاج الـ Object التاني قبل ما يقدر يكمل إنشاء نفسه.

وده بيخلي الـ Constructor Injection في الحالة دي غير قابل للحل بالطريقة العادية.

## **3. ليه الحلول دي مش بتنفع؟**

دي أهم جزئية في السؤال؛ لأن الـ Interviewer عايز يعرف هل أنت فاهم المشكلة ولا بتجرب Annotations وخلاص.

### **A. هل @Primary بتحل المشكلة؟**

لا.

خلينا نفهم وظيفة `@Primary` الأول.

افترض عندك أكتر من Implementation لنفس Interface:

```
public interface NotificationService {
    void send();
}
```

```
@Service
@Primary
public class EmailNotificationService
        implements NotificationService {
    public void send() {}
}
```

```
@Service
public class SmsNotificationService
        implements NotificationService {
    public void send() {}
}
```

لو Service طلب `NotificationService`، Spring هيختار الـ Implementation اللي عليها `@Primary`.

إذن:

- `@Primary` بتحل Ambiguity بين أكتر من Bean.
    
- Circular Dependency مشكلة في Dependency Graph نفسها.
    

يعني كل واحدة بتحل مشكلة مختلفة تماماً.

### **B. هل @Scope("prototype") بتحل المشكلة؟**

برضه لا، لو استخدمناها بالشكل ده.

أولاً نفهم الـ Scopes:

|Scope|السلوك|
|---|---|
|Singleton|Instance واحدة لكل Bean داخل الـ Container|
|Prototype|Instance جديدة عند كل طلب من الـ Container|

لو عملنا:

```
@Service
@Scope("prototype")
public class PaymentService {

    private final OrderService orderService;

    public PaymentService(OrderService orderService) {
        this.orderService = orderService;
    }
}
```

و `OrderService` لسه Singleton وبيطلب `PaymentService` في الـ Constructor، Spring هيضطر ينشئ `PaymentService` فوراً.

و`PaymentService` بدوره محتاج `OrderService`.

إذن الـ Cycle ما زالت موجودة!

**معلومة مهمة:** الـ Prototype Scope مش معناه إن Spring هيأجل إنشاء الـ Bean، هو بس بيغير سياسة إنشاء الـ Instances.

## **4. الحل الأول: @Lazy**

هنا بقى ندخل على حل مهم جداً.

يعني إيه Lazy Initialization؟

ببساطة: بدل ما Spring ينشئ الـ Bean الحقيقي فوراً، بيأجل إنشاءه لحد ما يتم طلبه فعلياً.

لكن فيه فرق مهم بين:

- `@Lazy` على Bean Definition.
    
- `@Lazy` على Injection Point.
    

في مثالنا هنستخدمها على الـ Injection Point.

### **الكود**

```
@Service
public class OrderService {

    private final PaymentService paymentService;

    public OrderService(@Lazy PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

```
@Service
public class PaymentService {

    private final OrderService orderService;

    public PaymentService(OrderService orderService) {
        this.orderService = orderService;
    }
}
```

إيه اللي اتغير؟

لما Spring ييجي ينشئ `OrderService`، مش هيحتاج ينشئ `PaymentService` الحقيقي فوراً.

بدل كده هيحقن له حاجة اسمها:

**Lazy Proxy**

يعني Object وسيط بيمثل الـ `PaymentService`.

### **طيب يعني إيه Proxy؟**

تخيل إنك بتتعامل مع موظف استقبال في شركة.

أنت بتطلب خدمة، وموظف الاستقبال بيوصلك بالشخص المسؤول عنها.

هو مش الشخص المسؤول نفسه، لكنه وسيط بينك وبينه.

نفس الفكرة هنا:

**Bean Creation with @Lazy**

خلينا نمشي في الـ Lifecycle:

1. Spring يبدأ إنشاء `OrderService`.
    
2. يحقن Lazy Proxy مكان `PaymentService`.
    
3. يقدر يكمل إنشاء `OrderService`.
    
4. Spring يبدأ إنشاء `PaymentService`.
    
5. يلاقي `OrderService` جاهز بالفعل.
    
6. يحقنه ويكمل إنشاء `PaymentService`.
    
7. لما `OrderService` يستدعي Method على الـ Proxy، الـ Proxy يوصل للـ Real Bean.
    

وبالتالي كسرنا الـ Cycle أثناء مرحلة الإنشاء.

**ملحوظة:** الـ Proxy مش هو الـ Service الحقيقي، لكنه بيوفر نفس الـ Interface اللي الكود بيتعامل معاها، وSpring بيستخدمه للوصول للـ Bean الحقيقي.

## **5. الحل المعماري الأفضل: Refactoring**

هنا بقى عايزك تفكر كـ Software Engineer مش مجرد Spring Developer.

لو عندي Service A محتاج Service B، وService B محتاج Service A، أسأل نفسي:

**ليه الاتنين محتاجين بعض أصلاً؟**

ممكن يكون عندنا Business Logic متوزع بشكل غلط.

خلينا نفترض:

- `OrderService` مسؤول عن إنشاء الطلبات.
    
- `PaymentService` مسؤول عن الدفع.
    
- الاتنين محتاجين يعملوا Validation مشترك.
    

بدل ما كل واحد يعتمد على التاني عشان ينفذ الـ Validation، نستخرج الـ Logic المشترك في Service ثالث.

**Before Refactoring**

OrderService

PaymentService

Circular Dependency

**After Refactoring**

OrderService

PaymentService

**SharedValidationService**

Common business logic

No Circular Dependency

الكود:

```
@Service
public class SharedValidationService {

    public void validate() {
        // Shared business validation
    }
}
```

```
@Service
public class OrderService {

    private final SharedValidationService validator;

    public OrderService(SharedValidationService validator) {
        this.validator = validator;
    }
}
```

```
@Service
public class PaymentService {

    private final SharedValidationService validator;

    public PaymentService(SharedValidationService validator) {
        this.validator = validator;
    }
}
```

كده كل Service بقى مسؤول عن شغله، والـ Shared Logic اتنقل لمكان مستقل.

وده أفضل من إننا نستخدم `@Lazy` لمجرد إننا نخفي المشكلة.

## **6. حل تاني: Spring Events**

في بعض الحالات، الـ Circular Dependency بتظهر لأن Service محتاج يعرف إن Service تاني خلص عملية معينة.

هنا ممكن نستخدم Event-Driven Communication.

مثلاً:

بعد ما `OrderService` ينشئ Order، يبعث Event.

```
@Service
public class OrderService {

    private final ApplicationEventPublisher publisher;

    public OrderService(ApplicationEventPublisher publisher) {
        this.publisher = publisher;
    }

    public void createOrder() {

        // Create order...

        publisher.publishEvent(
            new OrderCreatedEvent(101L)
        );
    }
}
```

نعرف الـ Event:

```
public record OrderCreatedEvent(Long orderId) {}
```

والـ `PaymentService` يسمع الـ Event:

```
@Service
public class PaymentService {

    @EventListener
    public void handleOrderCreated(OrderCreatedEvent event) {

        // Start payment process
        System.out.println(
            "Processing payment for order: " + event.orderId()
        );
    }
}
```

إيه اللي حصل؟

- `OrderService` مش محتاج يعرف `PaymentService`.
    
- `PaymentService` مش محتاج يعرف `OrderService`.
    
- الاتنين بيتعاملوا مع Event مشترك.
    

كده قللنا Coupling بين الـ Services.

ملحوظة: لو العملية محتاجة تنفيذ بعد نجاح الـ Database Transaction، ممكن تستخدم `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` بدل `@EventListener` العادي.

## **7. Common Interview Traps**

خلينا نراجع أهم النقاط اللي لازم تكون ثابتة عندك:

|السؤال|الإجابة|
|---|---|
|هل `@Primary` تحل Circular Dependency؟|لا، بتحل Bean Ambiguity|
|هل Prototype يمنع الـ Cycle؟|لا، مش بمجرد تغيير الـ Scope|
|هل `@Lazy` بتحلها؟|ممكن تكسر الـ Cycle باستخدام Proxy|
|هل Field Injection يحلها؟|ممكن يسمح ببعض Circular References، لكنه مش حل معماري|
|هل Constructor Injection أفضل؟|نعم، وبيكشف الـ Circular Dependencies مبكراً|
|أفضل حل Production؟|Refactoring لتصميم الـ Dependencies|

### **Spring Boot 2.6+**

من Spring Boot 2.6، Circular References بقت ممنوعة افتراضياً.

```
spring.main.allow-circular-references=false
```

ممكن تفعّلها:

```
spring.main.allow-circular-references=true
```

لكن ده مش حل بننصح بيه؛ لأنه بيسمح للـ Container بمحاولة معالجة بعض الدوائر، ومش هيحل كل الحالات، خصوصاً Constructor Injection Cycles.

## **8. اختبر فهمك - Interview Practice**

عايز أتأكد إنك فهمت الـ Mechanism مش حفظت الإجابة.

**Spring Circular Dependency Quiz**

0/3 answered

**Q****1****.** **لو A محتاج B عن طريق Constructor Injection، وB محتاج A بنفس الطريقة، إيه المشكلة الأساسية؟**

Spring مش بيدعم Constructor Injection

كل Constructor محتاج الـ Bean التاني قبل اكتمال إنشائه

لازم نستخدم @Primary

**Q****2****.** **إيه اللي بيحصل لما نحط @Lazy على Dependency B داخل Constructor بتاع A؟**

Spring يحذف الـ Dependency

Spring يحقن null مؤقتاً

Spring يحقن Proxy ويؤجل الوصول للـ Bean الحقيقي

**Q****3****.** **عندك Service A وService B بينهم Circular Dependency بسبب Shared Business Logic. إيه أفضل حل معماري؟**

استخدام @Primary

استخراج الـ Shared Logic في Component مستقل

تغيير Scope إلى Prototype

Check answers

**الخلاصة اللي عايزك تخرج بيها:**

- Circular Dependency = Dependency Graph فيها Cycle.
    
- Constructor Injection بيكشف المشكلة بوضوح لأن كل Bean محتاج التاني قبل الإنشاء.
    
- `@Lazy` بتستخدم Proxy لتأجيل إنشاء الـ Dependency الحقيقي.
    
- `@Primary` و`@Scope("prototype")` مش حلول للمشكلة دي.
    
- Refactoring هو الحل المعماري الأفضل، وSpring Events مناسبة لما يكون التواصل Event-Driven.
    

وأهم جملة في الانترفيو:

> `@Lazy` can break a circular dependency at bean initialization time, but it doesn't necessarily fix the underlying design problem. Refactoring the dependency graph is usually the preferred solution.