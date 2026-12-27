

## **إزاي نمنع الـ Threads إنها تبوّظ بيانات بعض؟**
20,25,39,56,82

في المرحلة الأولى اتعلمنا إزاي نعمل Threads ونشغّلها. دلوقتي هندخل على مشكلة مهمة جدًا: **إيه اللي يحصل لما أكتر من Thread يحاولوا يغيّروا نفس البيانات في نفس الوقت؟**

هنمشي بالترتيب ده:

1. Shared Resources وCritical Section.
    
2. Race Condition: المشكلة بتحصل إزاي؟
    
3. Locks: يعني إيه Thread تمسك Lock؟
    
4. `synchronized` Blocks.
    
5. `synchronized` Methods.
    
6. الفرق بين Instance Lock وClass Lock.
    
7. قواعد الـ Synchronization والـ Reentrant Locks.
    
8. Thread Safety.
    

## **1. Shared Resources — الموارد المشتركة**

خلينا نفترض إن عندنا برنامج حجز تذاكر سينما.

فيه متغير اسمه `remainingSeats` بيمثل عدد الكراسي المتاحة:

```
int remainingSeats = 1;
```

وعندنا 3 Threads، كل واحدة بتمثل مستخدم بيحاول يحجز كرسي.

كل Thread هتعمل الآتي:

1. تشوف هل فيه كراسي متاحة؟
    
2. لو فيه، تحجز كرسي.
    
3. تقلل عدد الكراسي المتاحة بواحد.
    

المشكلة إن الـ Threads التلاتة بيستخدموا نفس المتغير `remainingSeats`.

ده اسمه **Shared Resource**: مورد مشترك بين أكتر من Thread.

**تخيّل الموقف ده**

# **1 كرسي متاح**

Thread A

Thread B

Thread C

التلاتة بيبصوا على نفس عدد الكراسي، وكل واحد عايز يحجز.

المفروض واحد بس يقدر يحجز الكرسي الأخير. لكن هل ده مضمون لو سيبنا الـ Threads تشتغل من غير تنظيم؟ لأ.

وده يدخلنا على مفهوم مهم جدًا.

## **2. Race Condition — لما نتيجة البرنامج تعتمد على توقيت الـ Threads**

الـ Race Condition بتحصل لما Thread أو أكتر يقروا أو يغيّروا بيانات مشتركة بطريقة تخلي النتيجة النهائية تعتمد على ترتيب وتوقيت تنفيذهم.

خلينا نمثل المشكلة بمثال الكرسي الأخير:

|الخطوة|Thread A|Thread B|
|---|---|---|
|1|تقرأ `remainingSeats = 1`||
|2||تقرأ `remainingSeats = 1`|
|3|تقرر تحجز||
|4||تقرر تحجز|
|5|تقلل العدد إلى 0||
|6||تقلل العدد إلى 0|

إيه اللي حصل؟

- Thread A شافت إن فيه كرسي.
    
- Thread B شافت إن فيه كرسي برضه.
    
- الاتنين قرروا يحجزوا.
    
- في الحقيقة فيه كرسي واحد بس!
    

النتيجة إن البرنامج ممكن يسجل حجزين لنفس الكرسي.

**خد بالك:** المشكلة مش إن عملية الطرح غلط؛ المشكلة إن مجموعة العمليات كلها (القراءة، اتخاذ القرار، الحجز، وتحديث العدد) لازم تتعامل كأنها عملية واحدة محمية.

### **مثال Java مبسط**

```java
class Cinema {
    int remainingSeats = 1;

    void bookSeat() {
        if (remainingSeats > 0) {
            System.out.println("Booking seat...");
            remainingSeats--;
        } else {
            System.out.println("No seats available");
        }
    }
}
```

لو Thread A وThread B نادوا `bookSeat()` في نفس الوقت، ممكن الاتنين يعدّوا شرط `remainingSeats > 0` قبل ما أي واحدة تقلل العدد.

وده هو الـ Race Condition.

## **3. Critical Section — الجزء الحساس من الكود**

الـ Critical Section هي الجزء من الكود اللي بيتعامل مع بيانات مشتركة، ولازم نحميه من التداخل غير الآمن بين الـ Threads.

في مثال الحجز، الجزء ده هو:

```
if (remainingSeats > 0) {
    remainingSeats--;
}
```

لكن عمليًا، لو الحجز نفسه فيه خطوات إضافية، زي تسجيل الحجز في قاعدة البيانات، لازم نفكر في حماية العملية المنطقية كلها، مش مجرد سطر تقليل العدد.

**القاعدة:** أي كود بيقرأ ويعدّل حالة مشتركة بطريقة لازم تفضل متناسقة، محتاج تفكير في الـ Synchronization.

## **4. Synchronization — تنظيم الوصول للبيانات المشتركة**

الـ Synchronization معناها إننا ننظم دخول الـ Threads للجزء الحساس من الكود.

في Java، أشهر طريقة أساسية لعمل ده هي `synchronized`.

الفكرة ببساطة:

- Thread تدخل الجزء المحمي.
    
- تمسك Lock.
    
- أي Thread تانية محتاجة نفس الـ Lock تستنى.
    
- لما Thread الأولى تخرج من الجزء المحمي، الـ Lock يتحرر.
    
- Thread تانية تقدر تحاول تمسكه.
    

تخيّل باب أوضة ومعاه مفتاح واحد:

- اللي معاه المفتاح يدخل.
    
- الباقي يستنى بره.
    
- لما يخرج، يرجّع المفتاح.
    

**تصور مبسط للـ Lock**

**Thread A**

ماسكة الـ Lock

تدخل الـ Critical Section وتنفذ الكود.

**Thread B**

مستنية

مش هتدخل الجزء المحمي بنفس الـ Lock لحد ما يبقى متاح.

**Thread C**

مستنية

هي كمان محتاجة نفس الـ Lock.

## **5. Locks في Java — كل Object ليه Monitor Lock**

في Java، كل Object مرتبط بآلية Lock اسمها **Monitor Lock** أو Intrinsic Lock.

يعني لما نستخدم `synchronized` على Object معين، الـ Thread لازم تحصل على الـ Lock المرتبط بالـ Object ده قبل ما تدخل الجزء المحمي.

مثال:

```
Object lock = new Object();

synchronized (lock) {
    // Critical Section
}
```

هنا الـ Thread لازم تمسك الـ Lock الخاص بالـ `lock` object علشان تنفذ الكود الموجود جوه الـ Block.

**مهم جدًا:** الـ Lock مرتبط بالـ Object، مش باسم المتغير.

يعني لو عندنا:

```
Object lock1 = new Object();
Object lock2 = new Object();
```

فـ `lock1` و`lock2` ليهم Lock مختلف عن بعض.

وبالتالي Thread ممكن تمسك Lock بتاع `lock1`، وفي نفس الوقت Thread تانية تمسك Lock بتاع `lock2`.

وده مش تعارض؛ لأن كل واحدة بتحمي مورد أو جزء مختلف.

## **6. Synchronized Block — حماية جزء محدد من الميثود**

لو عندنا Method طويلة، وإحنا عايزين نحمي جزء معين بس منها، نستخدم `synchronized block`.

الصيغة:

```
synchronized (lockObject) {
    // Code that needs protection
}
```

مثال على الحجز:

```java
class Cinema {
    private int remainingSeats = 1;
    private final Object lock = new Object();

    void bookSeat() {
        synchronized (lock) {
            if (remainingSeats > 0) {
                System.out.println("Booking seat...");
                remainingSeats--;
            } else {
                System.out.println("No seats available");
            }
        }
    }
}
```



خلينا نفهم اللي حصل:

- `lock` هو الـ Object اللي هنستخدمه كـ Lock.
    
- أول Thread تدخل الـ Block تمسك الـ Lock.
    
- أي Thread تانية تحاول تدخل Block بيستخدم نفس الـ Lock هتستنى.
    
- لما الأولى تخرج، الـ Lock يتحرر.
    

بكده شرط التحقق والحجز وتحديث عدد الكراسي بقوا محميين مع بعض.

### **ليه عملنا Object مخصوص اسمه lock؟**

علشان نستخدمه كـ Lock واضح ومخصص للعملية دي.

وممكن نستخدم `this` بدلًا منه في حالات معينة، وهنشرح ده مع الـ Synchronized Methods.

### **نقطة مهمة: لازم الـ Lock يكون هو نفسه**

بص على المثال ده:

```java
class Counter {
    int count = 0;

    void increment() {
        Object lock = new Object();

        synchronized (lock) {
            count++;
        }
    }
}
```

هنا كل مرة `increment()` تتنادى، بيتعمل Object جديد.

يعني كل Thread ممكن يكون عندها Lock مختلف، وبالتالي مفيش حماية مشتركة حقيقية للـ `count`.

الأصح إننا نخلي الـ Lock Object مشترك:

```java
class Counter {
    int count = 0;
    private final Object lock = new Object();

    void increment() {
        synchronized (lock) {
            count++;
        }
    }
}
```

دلوقتي كل Threads اللي بتستخدم نفس الـ Counter instance هتتنافس على نفس الـ Lock.

### **ماذا لو الـ Lock Object كان** `null`**؟**

```java
Object lock = null;

synchronized (lock) {
    System.out.println("Hello");
}
```

ده هيؤدي إلى `NullPointerException`؛ لأن الـ synchronized block محتاج Object فعلي يمسك الـ Lock بتاعه.
# ### 5. أخطاء لازم تاخد بالك منها

- **`new Object()` جوه الميثود:** كل Thread هيبقى معاها Lock لوحدها، فمفيش حماية.
- **`lock = null`:** هيرمي `NullPointerException` لأن مفيش Object تمسك الـ Lock بتاعه.

## **7. مثال الـ Stack — ليه Push وPop محتاجين نفس الـ Lock؟**

دي من أهم أفكار الجزء ده في السكريبت.

خلينا نعمل Stack بسيط باستخدام Array.

الـ Stack عنده:

- Array لتخزين العناصر.
    
- متغير `top` بيحدد مكان آخر عنصر.
    
- `push()` لإضافة عنصر.
    
- `pop()` لإزالة عنصر.
    

**مثال شكل الـ Stack**

**30**

**20**

**10**

آخر عنصر اتضاف هو أول عنصر يخرج (LIFO).

الكود:

```java
class Stack {
    private int[] array;
    private int top = -1;

    Stack(int capacity) {
        array = new int[capacity];
    }

    public boolean isEmpty() {
        return top < 0;
    }

    public boolean isFull() {
        return top >= array.length - 1;
    }

    public boolean push(int value) {
        if (isFull()) {
            return false;
        }

        top++;
        array[top] = value;
        return true;
    }

    public int pop() {
        if (isEmpty()) {
            return -1;
        }

        int value = array[top];
        top--;
        return value;
    }
}
```

الكود ده شغال بشكل طبيعي مع Thread واحدة، لكن لو أكتر من Thread استخدمته في نفس الوقت، ممكن يحصل Race Condition.

### **إزاي المشكلة تحصل؟**

افترض إن الـ Stack فاضي:

```
top = -1;
```

وعندنا Thread بتعمل `push()` وThread تانية بتعمل `pop()`.

ممكن يحصل تداخل في الخطوات، وكل واحدة تشوف قيمة `top` في توقيت مختلف، وتعدّلها بطريقة تبوّظ حالة الـ Stack.

علشان كده محتاجين نحمي عمليات التعديل على الـ Stack.

### **الحل الأول: Synchronized Blocks**

```java
class Stack {
    private int[] array;
    private int top = -1;

    private final Object lock = new Object();

    Stack(int capacity) {
        array = new int[capacity];
    }

    public boolean push(int value) {
        synchronized (lock) {
            if (top >= array.length - 1) {
                return false;
            }

            top++;
            array[top] = value;
            return true;
        }
    }

    public int pop() {
        synchronized (lock) {
            if (top < 0) {
                return -1;
            }

            int value = array[top];
            top--;
            return value;
        }
    }
    
}
```

ركز في نقطة مهمة جدًا:

**استخدمنا نفس الـ Lock في** `push()` **و**`pop()`**.**

ليه؟

لأن الاتنين بيعدّلوا نفس الحالة المشتركة، وهي `top` والـ Array.

لو استخدمنا Lock مختلف لكل Method، ممكن Thread تدخل `push()` وThread تانية تدخل `pop()` في نفس الوقت، وده مش هيحل المشكلة.

مثال على التصميم الغلط:

```
private final Object pushLock = new Object();
private final Object popLock = new Object();
```

لو `push()` بتستخدم `pushLock` و`pop()` بتستخدم `popLock`، الاتنين مش هيمنعوا بعض؛ لأن كل واحدة ماسكة Lock مختلف.

**الخلاصة:** لو عمليتين لازم مايتنفذوش مع بعض بسبب إنهم بيعدّلوا نفس الحالة، لازم يتزامنوا على نفس الـ Lock.

```java 
public class ArrayStack {
    private final int[] arr;
    private int top = -1;
    private final Object lock = new Object();

    public ArrayStack(int capacity) {
        arr = new int[capacity];
    }

    public boolean push(int value) {
        synchronized (lock) {
            if (top == arr.length - 1) return false;   // مليان
            arr[++top] = value;
            return true;
        }
    }

    public int pop() {
        synchronized (lock) {
            if (top == -1) throw new IllegalStateException("Stack is empty");
            return arr[top--];
        }
    }

    public boolean isEmpty() {
        synchronized (lock) {
            return top == -1;
        }
    }
}
```
public void doWork() {
    synchronized (this) {
        // Entire method code
    }
}
```

تقدر تكتب:

```
public synchronized void doWork() {
    // Entire method code
}

```java

الاتنين بيستخدموا نفس الـ Lock في حالة الـ Instance Method، وهو `this`.

### **مثال Stack باستخدام Synchronized Methods**

``
class Stack {
    private int[] array;
    private int top = -1;

    Stack(int capacity) {
        array = new int[capacity];
    }

    public synchronized boolean push(int value) {
        if (top >= array.length - 1) {
            return false;
        }

        top++;
        array[top] = value;
        return true;
    }

    public synchronized int pop() {
        if (top < 0) {
            return -1;
        }

        int value = array[top];
        top--;
        return value;
    }
}
```

هنا كل من `push()` و`pop()` بيستخدموا Lock الخاص بنفس الـ Object.

لو Thread ماسكة Lock بتاع الـ Stack Object وبتنفذ `push()`، Thread تانية مش هتقدر تدخل `pop()` على نفس الـ Object لحد ما الـ Lock يتحرر.

### **الفرق بين Synchronized Block وSynchronized Method**

|المقارنة|Synchronized Block|Synchronized Method|
|---|---|---|
|الحماية|جزء محدد من الكود|الميثود كلها|
|تحديد الـ Lock|بتحدده بنفسك|Instance Method تستخدم `this`|
|المرونة|أعلى|أبسط|
|الاستخدام|لما تحمي جزء معين|لما تحمي الميثود كلها|

**ملحوظة:** الميثود العادية اللي مش `synchronized` تقدر تتنفذ حتى لو Thread تانية ماسكة Lock الخاص بالـ Object. الـ Lock مش بيمنع كل الوصول للـ Object؛ هو بينظم الدخول للكود اللي بيطلب نفس الـ Lock.

## **9. Reentrant Synchronization — هل Thread تقدر تدخل Synchronized Method من جوه Synchronized Method؟**

أيوه.

تخيّل إن عندنا:

```java
class Example {

    public synchronized void methodA() {
        methodB();
    }

    public synchronized void methodB() {
        System.out.println("Inside methodB");
    }
}
```

لما Thread تدخل `methodA()`، هتمسك Lock الخاص بالـ Object (`this`).

بعد كده `methodA()` تنادي `methodB()`.

هل `methodB()` هتستنى الـ Lock؟

لأ، لأن نفس الـ Thread بالفعل ماسكة الـ Lock.

الـ Intrinsic Locks في Java هي **Reentrant**، يعني نفس الـ Thread تقدر تمسك نفس الـ Lock أكتر من مرة.

لكن Thread مختلفة لسه مش هتقدر تدخل ميثود متزامنة على نفس الـ Lock إلا لما الأولى تسيبه.

## **10. Static Synchronized Methods — الفرق بين** `this` **و**`Class Lock`

دي نقطة مهمة جدًا في السكريبت.

عندنا نوعين من Synchronized Methods:

**أولًا: Instance Synchronized Method**

```java
//instance synchronized method
public synchronized void instanceMethod() {
    // ...
}
```

الـ Lock هنا هو الـ Object الحالي، يعني `this`.

**ثانيًا: Static Synchronized Method**

```
public static synchronized void staticMethod() {
    // ...
}
```

الـ Lock هنا مش `this`؛ لأن الميثود static ومش محتاجة Object معين.

الـ Lock بيكون الـ Class Object الخاص بالكلاس.

يعني مثلًا:

```
synchronized (Example.class) {
    // ...
}
```

وده معناه إن:

- Instance Method بتستخدم Lock خاص بالـ Object.
    
- Static Method بتستخدم Lock خاص بالكلاس نفسه.
    

### **مثال مهم**

```java
class Example {

    public synchronized void instanceMethod() {
        System.out.println("Instance method");
    }

    public static synchronized void staticMethod() {
        System.out.println("Static method");
    }
}
```

هل Thread بتنفذ `instanceMethod()` تمنع Thread تانية من تنفيذ `staticMethod()`؟

لأ، لأن كل واحدة بتستخدم Lock مختلف.

**نوعين مختلفين من الـ Locks**

**Instance Method**

`this` — Lock خاص بالـ Object نفسه.

**Static Method**

`Example.class` — Lock خاص بالكلاس.

امتلاك Lock واحد لا يمنع الدخول باستخدام Lock مختلف.

ولو عندك Objectين مختلفين من نفس الكلاس، كل واحد ليه Instance Lock مستقل.

يعني Thread تقدر تنفذ `instanceMethod()` على `obj1`، وفي نفس الوقت Thread تانية تنفذها على `obj2`؛ لأن كل Object له Lock مختلف.

## **11. قواعد الـ Synchronization**

خلينا نجمع القواعد المهمة:

1. الـ Thread لازم تحصل على الـ Lock المرتبط بالـ Object قبل ما تدخل الـ Synchronized Section.
    
2. لو Thread تانية ماسكة نفس الـ Lock، الـ Thread الجديدة هتدخل حالة `BLOCKED` وهي مستنية.
    
3. لما Thread تخرج من الـ Synchronized Section، الـ Lock بيتحرر.
    
4. ترتيب حصول الـ Threads على الـ Lock مش مضمون؛ متفترضش إن اللي استنى الأول هو اللي هيدخل الأول.
    
5. نفس الـ Thread تقدر تدخل Synchronized Methods متعددة بتستخدم نفس الـ Lock؛ لأن الـ Locks في Java Reentrant.
    
6. الـ Static Synchronized Method بتستخدم Class Lock، بينما الـ Instance Synchronized Method بتستخدم Object Lock.
    
7. الـ Synchronized Block لازم يكون له Lock Object غير `null`.
    

## **12. Race Condition vs Thread Safety**

خلينا نفرّق بين المصطلحين:

**Race Condition:** مشكلة بتحصل بسبب تداخل تنفيذ الـ Threads على بيانات مشتركة، فتظهر نتيجة غير صحيحة أو غير متوقعة.

**Thread Safety:** وصف لتصميم كلاس أو كود يضمن إن حالة البيانات تفضل صحيحة ومتناسقة حتى مع استخدام أكتر من Thread في نفس الوقت.

مثال مشهور:

- `StringBuffer`: Thread-safe.
    
- `StringBuilder`: مش Thread-safe.
    

وده مش معناه إن `StringBuilder` غلط؛ هو مناسب جدًا لما تكون بتستخدمه من Thread واحدة أو بتدير التزامن بنفسك.

## **13. ملخص المرحلة في خريطة واحدة**

#chatgpt-mermaid-_r_q9_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI","Helvetica","Apple Color Emoji","Arial",sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_q9_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_q9_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_q9_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_q9_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_q9_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_q9_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_q9_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_q9_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_q9_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_q9_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_q9_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_q9_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_q9_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI","Helvetica","Apple Color Emoji","Arial",sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_q9_ p{margin:0;}#chatgpt-mermaid-_r_q9_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI","Helvetica","Apple Color Emoji","Arial",sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_q9_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_q9_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_q9_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_q9_ .label text,#chatgpt-mermaid-_r_q9_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_q9_ .node rect,#chatgpt-mermaid-_r_q9_ .node circle,#chatgpt-mermaid-_r_q9_ .node ellipse,#chatgpt-mermaid-_r_q9_ .node polygon,#chatgpt-mermaid-_r_q9_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_q9_ .rough-node .label text,#chatgpt-mermaid-_r_q9_ .node .label text,#chatgpt-mermaid-_r_q9_ .image-shape .label,#chatgpt-mermaid-_r_q9_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_q9_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_q9_ .rough-node .label,#chatgpt-mermaid-_r_q9_ .node .label,#chatgpt-mermaid-_r_q9_ .image-shape .label,#chatgpt-mermaid-_r_q9_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_q9_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_q9_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_q9_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_q9_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_q9_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_q9_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_q9_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_q9_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_q9_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_q9_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_q9_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_q9_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_q9_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI","Helvetica","Apple Color Emoji","Arial",sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_q9_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_q9_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_q9_ .icon-shape,#chatgpt-mermaid-_r_q9_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_q9_ .icon-shape p,#chatgpt-mermaid-_r_q9_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_q9_ .icon-shape .label rect,#chatgpt-mermaid-_r_q9_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_q9_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_q9_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_q9_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_q9_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_q9_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_q9_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_q9_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_q9_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_q9_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_q9_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_q9_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_q9_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_q9_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_q9_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_q9_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_q9_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_q9_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_q9_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_q9_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_q9_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_q9_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_q9_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_q9_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_q9_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_q9_ .node rect,#chatgpt-mermaid-_r_q9_ .node circle,#chatgpt-mermaid-_r_q9_ .node ellipse,#chatgpt-mermaid-_r_q9_ .node polygon,#chatgpt-mermaid-_r_q9_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_q9_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_q9_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2px,2px;}#chatgpt-mermaid-_r_q9_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_q9_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_q9_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI","Helvetica","Apple Color Emoji","Arial",sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Multiple ThreadsShared ResourceAccess withoutsynchronization?Race ConditionUse SynchronizationAcquire Object LockExecute Critical SectionRelease LockAnother Thread can proceedYesNo

## **14. اختبر فهمك**

**اختبار المرحلة التانية**

0/5 إجابات

**1****.** **عندك Thread A ماسكة Lock الخاص بـ object1. هل Thread B تقدر تدخل synchronized block بيستخدم object2؟**

لا، أي Lock بيمنع كل الـ Threads

أيوه، لو object2 مختلف وله Lock مختلف

لازم تستنى Thread A تخلص

**2****.** **ليه push وpop لازم يستخدموا نفس الـ Lock في مثال الـ Stack؟**

علشان الاتنين بيعدّلوا نفس الحالة المشتركة

علشان Java بتفرض إن كل Methods تستخدم Lock واحد

علشان نخلي التنفيذ أسرع

**3****.** **الـ Lock المستخدم في Instance Synchronized Method هو؟**

ClassName.class

this

أي Object عشوائي

**4****.** **الـ Lock المستخدم في Static Synchronized Method هو؟**

this

new Object()

Class Object الخاص بالكلاس

**5****.** **لو Thread دخلت synchronized method وبعدها نادت synchronized method تانية على نفس الـ Object، إيه اللي يحصل؟**

تستنى نفسها

تقدر تدخل لأن الـ Lock Reentrant

يحصل Deadlock دائمًا

صحّح إجاباتي

**كده المرحلة التانية خلصت.** ركّز خصوصًا على الفرق بين الـ Lock الخاص بـ `this` والـ Lock الخاص بـ `Class`، وليه `push()` و`pop()` لازم يستخدموا نفس الـ Lock.

المرحلة التالتة هتكمل مع `volatile` وباقي مفاهيم الـ Threads زي `wait`, `notify`, `interrupt` وحالات الـ Thread. مش هبدأها غير لما تطلبها.