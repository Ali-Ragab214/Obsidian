
# **المرحلة التالتة: Volatile, Producer–Consumer & Thread Communication**

## **إزاي الـ Threads تشارك البيانات وتستنى بعض من غير ما البرنامج يهنّج؟**

في المرحلتين اللي فاتوا اتعلمنا نشغّل أكتر من Thread، ونحمي البيانات المشتركة باستخدام `synchronized`.

لكن لسه عندنا 3 مشاكل مهمة:

1. **Visibility:** لو Thread غيّرت قيمة، هل باقي الـ Threads هتشوف التغيير؟
    
2. **Coordination:** لو Thread محتاجة بيانات مش موجودة، تعمل إيه بدل ما تفضل تحاول؟
    
3. **Thread Lifecycle:** إيه الحالات اللي الـ Thread بتمر بيها؟ وإزاي نوقفها أو نصحيها؟
    

هنبدأ بـ `volatile`، وبعدها نطبّق Producer–Consumer باستخدام `wait()` و`notify()` و`notifyAll()`، ونفهم حالات الـ Thread والـ `sleep()` والـ `interrupt()`.

## **1. Visibility Problem — مشكلة إن Thread مش شايفة تحديث Thread تانية**

خلينا نبدأ بمثال بسيط جدًا.

عندنا Thread اسمها `Worker` بتفضل تشتغل طول ما `flag` قيمتها `true`.

وفي Thread تانية عايزين نستخدمها علشان نوقف الـ Worker بتغيير قيمة `flag` إلى `false`.

```
class Worker {
    boolean flag = true;

    void work() {
        while (flag) {
            // Keep working
        }

        System.out.println("Worker stopped");
    }
}
```

تخيّل إن عندنا Thread بتنفذ `work()`، وThread تانية بتعمل:

```
worker.flag = false;
```

إحنا متوقعين إن الـ Worker تشوف إن `flag` بقت `false` وتخرج من الـ Loop.

لكن المشكلة إن ده مش مضمون بالشكل اللي إحنا متخيلينه.

### **ليه؟**

الـ CPU بيستخدم Cache لتسريع الوصول للبيانات، والـ Threads ممكن تقرأ وتتعامل مع قيم منسوخة أو مخزنة مؤقتًا بدل ما كل قراءة تكون وصول مباشر للـ Main Memory.

ممكن يحصل السيناريو ده:

1. Thread A تقرأ `flag = true`.
    
2. Thread A تفضل تستخدم القيمة القديمة.
    
3. Thread B تغيّر `flag` إلى `false`.
    
4. Thread A مش بالضرورة تشوف التغيير بالشكل المطلوب.
    
5. ممكن تفضل شغالة في الـ Loop.
    

**المشكلة: Thread B غيّرت القيمة، لكن Thread A مش شايفة التحديث**

**Thread A**

# **true**

القيمة اللي بتقرأها

**Thread B**

# **false**

القيمة اللي كتبتها

ده تصور تعليمي لمشكلة الـ Visibility، مش وصف حرفي لكل تفاصيل الـ CPU Cache.

## **2. Volatile Keyword — حل مشكلة الـ Visibility**

Java عندها Keyword اسمها `volatile`.

لما نعلن عن متغير إنه `volatile`، بنضمن إن قراءة وكتابة المتغير تتمتع بضمانات Visibility بين الـ Threads، بحيث التغييرات تبقى مرئية للـ Threads اللي بتقرأه وفق قواعد الـ Java Memory Model.

نعدّل المثال:

```
class Worker {
    volatile boolean flag = true;

    void work() {
        while (flag) {
            // Keep working
        }

        System.out.println("Worker stopped");
    }
}
```

دلوقتي لما Thread تانية تعمل:

```
worker.flag = false;
```

الـ Worker تقدر تشوف التحديث وتخرج من الـ Loop.

### **مثال كامل**

```
class Worker {
    private volatile boolean running = true;

    public void work() {
        while (running) {
            System.out.println("Working...");
        }

        System.out.println("Stopped");
    }

    public void stop() {
        running = false;
    }
}

public class Main {
    public static void main(String[] args) throws InterruptedException {
        Worker worker = new Worker();

        Thread t1 = new Thread(() -> worker.work());

        t1.start();

        Thread.sleep(100);

        worker.stop();
    }
}
```

**ملاحظة مهمة:** `volatile` بتحل مشكلة الـ Visibility، لكنها مش بديل عن `synchronized` في كل الحالات.

مثلاً:

```
volatile int count = 0;

count++;
```

السطر `count++` مش Atomic؛ لأنه في الحقيقة عبارة عن قراءة ثم زيادة ثم كتابة. ممكن Threadين يقرأوا نفس القيمة ويكتبوا نفس النتيجة، فتضيع زيادة.

إذن:

- `volatile`: Visibility وترتيب بعض عمليات الذاكرة.
    
- `synchronized`: Mutual Exclusion بالإضافة إلى ضمانات Visibility.
    
- لو محتاج عملية زيادة Atomic من غير Lock، فيه أدوات زي `AtomicInteger`.
    

## **3. Singleton Pattern — استخدام** `volatile` **مع Double-Checked Locking**

السكريبت بيستخدم مثال الـ Singleton علشان يوضح أهمية الـ `volatile`.

الـ Singleton Design Pattern فكرته إن الكلاس يكون ليه Instance واحدة بس، والناس كلها تستخدم نفس الـ Instance.

مثال مبسط:

```
class TV {
    private static TV instance;

    private TV() {
    }

    public static TV getInstance() {
        if (instance == null) {
            instance = new TV();
        }

        return instance;
    }
}
```

لكن فيه مشكلة لو أكتر من Thread نادت `getInstance()` في نفس الوقت:

- Thread A تلاقي `instance == null`.
    
- Thread B تلاقي `instance == null` برضه.
    
- الاتنين ممكن ينشئوا Object جديد.
    
- كده بقى عندنا أكتر من Instance، وده كسر فكرة Singleton.
    

### **Double-Checked Locking**

ممكن نستخدم `synchronized` مع فحصين:

```
class TV {
    private static volatile TV instance;

    private TV() {
    }

    public static TV getInstance() {
        if (instance == null) {
            synchronized (TV.class) {
                if (instance == null) {
                    instance = new TV();
                }
            }
        }

        return instance;
    }
}
```

نفهمها واحدة واحدة:

1. أول `if` بتشوف هل الـ Instance موجودة بالفعل؟ لو موجودة، مش محتاجين ندخل الـ Lock.
    
2. لو `null`، ندخل `synchronized` على `TV.class`.
    
3. نعمل فحص تاني؛ لأن ممكن Thread تانية تكون أنشأت الـ Instance وإحنا مستنيين الـ Lock.
    
4. لو لسه `null`، ننشئ الـ Object.
    
5. نرجّع نفس الـ Instance بعد كده.
    

**ليه** `volatile` **هنا؟**

علشان يضمن Visibility، وكمان يضمن ترتيب نشر عملية إنشاء الـ Object بشكل آمن وفق Java Memory Model. وده مهم جدًا مع Double-Checked Locking؛ لأن مجرد `synchronized` على الفحص الداخلي مش كفاية لو المتغير نفسه مش `volatile`.

## **4. Producer–Consumer Problem — المنتج والمستهلك**

ده من أشهر الأمثلة في الـ Multithreading.

تخيّل عندك مخزن (Queue):

- **Producer:** Thread بتضيف عناصر للمخزن.
    
- **Consumer:** Thread بتسحب عناصر من المخزن.
    

المخزن عنده Capacity محددة.

مثلاً Capacity = 2:

**Queue — السعة القصوى عنصرين**

**Producer**

إضافة عناصر

**Queue**

2 / 2

10

20

المخزن ممتلئ

**Consumer**

سحب عناصر

عندنا حالتين:

- لو الـ Queue فاضية، الـ Consumer مينفعش تسحب عنصر.
    
- لو الـ Queue مليانة، الـ Producer مينفعش تضيف عنصر جديد.
    

السؤال: هل نخلي الـ Thread تفضل تلف في Loop وتشيّك على الحالة طول الوقت؟

ممكن، وده اسمه Busy Waiting، لكنه بيهدر وقت الـ CPU.

الأفضل إن الـ Thread تستنى لحد ما الحالة تتغير، وده دور `wait()` و`notify()`.

## **5. wait() — خلي الـ Thread تستنى وتسيب الـ Lock**

الميثود `wait()` موجودة في `Object`، مش في `Thread`.

يعني أي Object في Java عنده:

```
wait();
notify();
notifyAll();
```

لما Thread تنفذ:

```
synchronized (lock) {
    lock.wait();
}
```

بيحصل الآتي:

1. الـ Thread لازم تكون ماسكة Lock الخاص بـ `lock`.
    
2. تنفذ `wait()`.
    
3. تدخل حالة Waiting.
    
4. تتضاف إلى Waiting Set الخاصة بالـ Object.
    
5. **تسيب الـ Lock الخاص بالـ Object ده** علشان Threads تانية تقدر تدخل وتغيّر الحالة.
    

ودي نقطة مهمة جدًا: `wait()` بتسيب الـ Lock، بعكس `sleep()`.

### **مثال تخيّلي**

الـ Consumer دخلت المخزن، لقت الـ Queue فاضية.

بدل ما تفضل تحاول تسحب عنصر مش موجود، تعمل `wait()`.

كده هي بتسيب الـ Lock، والـ Producer تقدر تدخل تضيف عنصر.

## **6. notify() وnotifyAll()**

بعد ما الـ Producer تضيف عنصر، لازم تبلغ الـ Consumers اللي مستنية إن فيه عنصر بقى موجود.

هنا نستخدم:

```
lock.notify();
```

أو:

```
lock.notifyAll();
```

الفرق:

|Method|وظيفتها|
|---|---|
|`notify()`|توقّظ Thread واحدة من الـ Threads المنتظرة على نفس الـ Object|
|`notifyAll()`|توقّظ كل الـ Threads المنتظرة على نفس الـ Object|

**مهم:** كلمة توقّظ هنا مش معناها إن الـ Thread هتبدأ تنفيذ فورًا.

الـ Thread اللي اتعمل لها Notify لازم تستنى الـ Lock يتحرر، وبعدها تنافس باقي الـ Threads علشان تحصل عليه.

وكمان `notify()` و`notifyAll()` لازم يتنادوا من Thread ماسكة نفس الـ Object Lock، عادةً جوه `synchronized` على نفس الـ Object.

## **7. تطبيق Producer–Consumer في Java**

هنبني Blocking Queue بسيطة باستخدام `LinkedList`.

المطلوب:

- Queue لها Capacity.
    
- `add()` تضيف عنصر لو فيه مساحة.
    
- لو Queue مليانة، الـ Producer تستنى.
    
- `remove()` تسحب عنصر لو فيه عناصر.
    
- لو Queue فاضية، الـ Consumer تستنى.
    
- بعد الإضافة أو الحذف، نعمل `notifyAll()` علشان نبلغ الـ Threads المنتظرة.
    

### **الكود الكامل**

```
import java.util.LinkedList;
import java.util.Queue;

class BlockingQueue {

    private Queue<Integer> queue = new LinkedList<>();
    private int capacity;

    public BlockingQueue(int capacity) {
        this.capacity = capacity;
    }

    public synchronized void add(int item)
            throws InterruptedException {

        while (queue.size() == capacity) {
            wait();
        }

        queue.add(item);

        System.out.println("Added: " + item);

        notifyAll();
    }

    public synchronized int remove()
            throws InterruptedException {

        while (queue.isEmpty()) {
            wait();
        }

        int item = queue.poll();

        System.out.println("Removed: " + item);

        notifyAll();

        return item;
    }
}
```

### **نفهم الكود بالتفصيل**

**أولًا:** `add()`

```
public synchronized void add(int item)
```

الميثود synchronized، يعني الـ Thread لازم تمسك Lock الخاص بالـ BlockingQueue Object.

```
while (queue.size() == capacity) {
    wait();
}
```

لو الـ Queue مليانة:

- الـ Thread تعمل `wait()`.
    
- تسيب الـ Lock.
    
- تستنى لحد ما Thread تانية تحذف عنصر وتعمل Notify.
    

```
queue.add(item);
notifyAll();
```

بعد إضافة العنصر، بنبلغ كل الـ Threads المنتظرة؛ لأن ممكن يكون فيه Consumers مستنية إن الـ Queue يبقى فيها عنصر.

**ثانيًا:** `remove()`

```
while (queue.isEmpty()) {
    wait();
}
```

لو الـ Queue فاضية، الـ Consumer تستنى وتسيب الـ Lock.

```
int item = queue.poll();
notifyAll();
```

بعد ما نسحب العنصر، ممكن يكون فيه Producers مستنية مكان فاضي. فبنبلغهم كلهم.

### **ليه استخدمنا** `while` **مش** `if`**؟**

دي من أهم نقاط السكريبت، وبتتسأل في الانترفيو.

غلط:

```
if (queue.isEmpty()) {
    wait();
}
```

صح:

```
while (queue.isEmpty()) {
    wait();
}
```

السبب إن الـ Thread لما تصحى من `wait()` مش مضمون إن الشرط اللي كانت مستنياه لسه متحقق.

مثال:

1. Consumer A لقت الـ Queue فاضية، وعملت `wait()`.
    
2. Producer أضافت عنصر وعملت `notifyAll()`.
    
3. Consumer A وConsumer B اتصحوا.
    
4. Consumer B حصلت على الـ Lock الأول وسحبت العنصر.
    
5. Consumer A حصلت على الـ Lock بعد كده، لكن الـ Queue بقت فاضية تاني!
    

لو استخدمنا `if`، Consumer A هتكمل التنفيذ رغم إن مفيش عنصر.

لكن `while` هتخليها تعيد فحص الشرط، ولو لسه فاضية هتعمل `wait()` تاني.

وفيه سبب إضافي: Java تسمح بـ Spurious Wakeups، يعني Thread ممكن تصحى من `wait()` حتى من غير Notify واضح.

**احفظ القاعدة: دايمًا افحص شرط الـ wait داخل while.**

## **8. Thread States — الحالات الستة للـ Thread**

في Java عندنا Enum اسمه:

```
Thread.State
```

وبيحتوي على 6 حالات رسمية.

## **Java Thread Lifecycle**

1. **NEW**
    
    عملنا Thread Object، لكن لسه ما ناديناش `start()`.
    
2. **RUNNABLE**
    
    بعد `start()`، الـ Thread بقت مؤهلة للتنفيذ، سواء كانت حاليًا بتنفذ أو مستنية دورها على الـ CPU.
    
3. **BLOCKED**
    
    مستنية تحصل على Monitor Lock علشان تدخل `synchronized` method أو block.
    
4. **WAITING**
    
    مستنية Thread أو حدث يصحيها، زي `wait()` من غير Timeout أو `join()` من غير Timeout.
    
5. **TIMED****_****WAITING**
    
    مستنية لمدة زمنية محددة، زي `sleep()` أو `wait(time)` أو `join(time)`.
    
6. **TERMINATED**
    
    الـ Thread خلصت تنفيذ `run()`، ومش ممكن نبدأ نفس الـ Thread Object مرة تانية.
    

### **إزاي نعرف حالة Thread؟**

باستخدام:

```
thread.getState();
```

مثال:

```
Thread t1 = new Thread(() -> {
    System.out.println("Working...");
});

System.out.println(t1.getState());

t1.start();

System.out.println(t1.getState());
```

أول طباعة هتكون `NEW`.

بعد `start()` ممكن تشوف `RUNNABLE`، لكن مش مضمون تشوف حالة بعينها في الطباعة التانية؛ لأن الـ Scheduler ممكن يغيّر الحالة بسرعة.

### **ملاحظة مهمة عن RUNNABLE**

في بعض الشروحات بنقسمها إلى:

- Ready: مستنية دورها.
    
- Running: بتنفذ حاليًا.
    

لكن Java بتجمع الحالتين دول تحت اسم `RUNNABLE` في `Thread.State`.

## **9. BLOCKED vs WAITING — الفرق بينهم**

دي نقطة مهمة جدًا.

|BLOCKED|WAITING|
|---|---|
|مستنية Lock|مستنية إشارة أو حدث|
|بتحاول تدخل Synchronized Section|ممكن تكون عملت `wait()`|
|لا تحتاج Notify لكي تنافس على الـ Lock|تحتاج حدث إيقاظ أو Interrupt أو سبب آخر|

مثال BLOCKED:

```
synchronized (lock) {
    // Thread A holds the lock
}
```

لو Thread B حاولت تدخل نفس الـ synchronized section والـ Lock مع Thread A، هتبقى `BLOCKED`.

مثال WAITING:

```
synchronized (lock) {
    lock.wait();
}
```

الـ Thread هنا هتسيب الـ Lock وتدخل `WAITING`.

### **نقطة مهمة جدًا في** `wait()` **و**`notify()`

لما Thread تعمل `wait()` على Object معين، هي بتسيب Lock الخاص بالـ Object ده فقط.

لو كانت ماسكة Locks تانية، مش معناها إنها هتسيبهم كلهم.

## **10. sleep() — خلّي الـ Thread تنام**

الميثود:

```
Thread.sleep(1000);
```

معناها إن الـ Thread الحالية تتوقف مؤقتًا لمدة 1000 milliseconds، يعني ثانية واحدة.

مثال:

```
public class Main {

    public static void main(String[] args)
            throws InterruptedException {

        System.out.println("Start");

        Thread.sleep(2000);

        System.out.println("After 2 seconds");
    }
}
```

### **إيه اللي بيحصل؟**

- تطبع `Start`.
    
- الـ Main Thread تدخل `TIMED_WAITING`.
    
- بعد الوقت المحدد، ترجع مؤهلة للتنفيذ.
    
- تطبع `After 2 seconds`.
    

### **أهم فرق بين sleep وwait**

|المقارنة|`sleep()`|`wait()`|
|---|---|---|
|موجودة في|Thread|Object|
|بتعمل إيه؟|توقف مؤقت|تستنى Notification أو سبب إيقاظ|
|بتسيب الـ Lock؟|لأ|أيوه، Lock الخاص بالـ Object المستدعى عليه|
|محتاجة synchronized؟|لأ|أيوه، لازم تكون ماسك نفس الـ Object Monitor|
|الحالة|TIMED_WAITING|WAITING أو TIMED_WAITING|

مثال يوضح إن `sleep()` مش بتسيب الـ Lock:

```
class Example {

    public synchronized void methodA() {
        try {
            System.out.println("A entered");

            Thread.sleep(3000);

            System.out.println("A finished");

        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }

    public synchronized void methodB() {
        System.out.println("B entered");
    }
}
```

لو Thread A دخلت `methodA()` ونامت، Thread B مش هتقدر تدخل `methodB()` على نفس الـ Object؛ لأن A لسه ماسكة الـ Lock.

**افتكر:** `sleep()` توقف الـ Thread، لكنها مش بتفرّغ الـ Lock.

## **11. Interrupt — إزاي نطلب من Thread توقف الانتظار؟**

في Java فيه ميثود:

```
thread.interrupt();
```

دي مش معناها إن Java هتقتل الـ Thread بالقوة.

هي معناها إننا بنبعت للـ Thread إشارة Interrupt.

والـ Thread نفسها لازم تتعامل مع الإشارة دي.

### **مثال**

```
public class Main {

    public static void main(String[] args) {

        Thread worker = new Thread(() -> {
            try {
                System.out.println("Worker started");

                Thread.sleep(10000);

                System.out.println("Worker finished sleeping");

            } catch (InterruptedException e) {
                System.out.println("Worker interrupted!");
            }
        });

        worker.start();

        worker.interrupt();
    }
}
```

هنا الـ Thread ممكن تستقبل Interrupt أثناء النوم، فتخرج من `sleep()` عن طريق `InterruptedException`.

**ملحوظة:** توقيت الإشارة ممكن يكون قبل دخول الـ Thread إلى `sleep()` أو أثناءها. المهم إن Interrupt مش عملية قتل إجبارية.

### **مثال عملي أفضل: إيقاف Worker بطريقة منظمة**

```
class Worker implements Runnable {

    @Override
    public void run() {

        while (!Thread.currentThread().isInterrupted()) {

            System.out.println("Working...");

            try {
                Thread.sleep(500);
            } catch (InterruptedException e) {

                Thread.currentThread().interrupt();

                break;
            }
        }

        System.out.println("Worker stopped");
    }
}
```

ليه عملنا:

```
Thread.currentThread().interrupt();
```

لأن لما `sleep()` ترمي `InterruptedException`، الـ Interrupt Status بيتعمله Clear.

فلو عايزين نحافظ على الإشارة علشان كود أعلى يعرف إن حصل Interrupt، بنرجّعها تاني باستخدام `interrupt()`.

### **الفرق بين** `isInterrupted()` **و**`interrupted()`

```
thread.isInterrupted();
```

بتفحص حالة الـ Interrupt للـ Thread المحددة، من غير ما تمسحها.

أما:

```
Thread.interrupted();
```

بتفحص حالة الـ Interrupt للـ Current Thread وبتعمل Clear للحالة بعد القراءة.

دي نقطة مهمة جدًا في الانترفيو.

## **12. join() — خلي Thread تستنى Thread تانية تخلص**

افترض عندنا Main Thread شغّلت Worker Thread.

```
Thread worker = new Thread(() -> {
    System.out.println("Worker started");
});

worker.start();

System.out.println("Main finished");
```

ممكن Main تطبع `Main finished` قبل أو بعد طباعة الـ Worker؛ لأن الاتنين بيشتغلوا بشكل مستقل.

لكن لو عايزين Main تستنى Worker تخلص، نستخدم `join()`:

```
public class Main {

    public static void main(String[] args)
            throws InterruptedException {

        Thread worker = new Thread(() -> {
            System.out.println("Worker started");

            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }

            System.out.println("Worker finished");
        });

        worker.start();

        worker.join();

        System.out.println("Main finished");
    }
}
```

الترتيب هنا مضمون:

1. Worker started
    
2. Worker finished
    
3. Main finished
    

لأن الـ Main Thread استنت انتهاء الـ Worker عند `join()`.

### **أنواع join**

```
worker.join();
```

تستنى لحد ما الـ Thread تخلص.

```
worker.join(1000);
```

تستنى بحد أقصى 1000 milliseconds.

## **13. yield() — التنازل عن فرصة التنفيذ**

فيه ميثود اسمها:

```
Thread.yield();
```

معناها إن الـ Thread الحالية بتدي Scheduler اقتراح إنها تسيب فرصة لغيرها.

لكن خد بالك:

- دي مجرد Hint للـ Scheduler.
    
- مش ضمان إن Thread تانية هتشتغل.
    
- مش ضمان لترتيب معين.
    
- مش وسيلة Synchronization.
    

## **14. إيه اللي بيحصل بعد notify() بالظبط؟**

دي نقطة بتربط كل اللي اتعلمناه.

افترض إن Consumer عملت:

```
synchronized (queue) {
    queue.wait();
}
```

وبعد شوية Producer عملت:

```
synchronized (queue) {
    queue.notifyAll();
}
```

هل Consumer هتشتغل فورًا؟ لأ.

الترتيب:

1. Consumer تدخل `WAITING` وتسيب Lock الـ Queue.
    
2. Producer تمسك Lock الـ Queue وتضيف عنصر.
    
3. Producer تنادي `notifyAll()`.
    
4. Consumer تتشال من Waiting Set وتبدأ تنافس على الـ Lock.
    
5. لو الـ Producer لسه ماسكة الـ Lock، Consumer تستنى.
    
6. بعد ما الـ Producer تخرج وتسيب الـ Lock، Consumer ممكن تمسكه.
    
7. ترجع من سطر `wait()` وتعيد فحص الشرط داخل `while`.
    

**مسار الـ Consumer**

1. RUNNABLE
    
    تبدأ تنفيذ `remove()`.
    
2. WAITING
    
    تلاقي الـ Queue فاضية وتعمل `wait()`.
    
3. Notified
    
    Producer تنادي `notifyAll()`.
    
4. BLOCKED
    
    مستنية تسترجع الـ Lock.
    
5. RUNNABLE
    
    تمسك الـ Lock وتكمل بعد `wait()`.
    

## **15. Timed Waiting — الانتظار بوقت محدد**

فيه Methods تقدر تحدد لها مدة انتظار.

```
Thread.sleep(2000);
```

تنام لمدة ثانيتين.

```
lock.wait(2000);
```

تستنى Notification أو انتهاء المدة.

```
worker.join(2000);
```

تستنى الـ Worker بحد أقصى ثانيتين.

الفرق بين Timeout وInterrupt:

- **Timeout:** الوقت المحدد خلص، والـ Thread تقدر تكمل لما تحصل على فرصة التنفيذ والـ Lock المطلوب.
    
- **Interrupt:** Thread تانية بعتت Interrupt، ولو الـ Thread كانت في `sleep()` أو `wait()` أو `join()`، ممكن تستقبل `InterruptedException`.
    

مش لازم نعرف من رجوع `wait(timeout)` لوحده هل حصل Notify ولا Timeout؛ لأن الرجوع ممكن يحصل لأي من السببين.

## **16. ملخص الفرق بين أهم Methods**

|Method|بتعمل إيه؟|بتسيب Lock؟|
|---|---|---|
|`start()`|تبدأ Thread جديدة|لا ينطبق|
|`run()`|تنفذ الميثود كاستدعاء عادي لو ناديتها بنفسك|لا ينطبق|
|`sleep()`|توقف Thread مؤقتًا|لا|
|`wait()`|تستنى على Object|نعم، Lock الخاص به|
|`notify()`|توقّظ Thread منتظرة على Object|لا|
|`notifyAll()`|توقّظ كل المنتظرين على Object|لا|
|`interrupt()`|تبعت Interrupt Signal|مش بالضرورة|
|`join()`|تستنى انتهاء Thread أخرى|لا ينطبق|
|`yield()`|تقترح على Scheduler إعطاء فرصة لغيرها|لا ينطبق|

## **17. أهم أخطاء لازم تتجنبها**

1. استخدام `if` بدل `while` مع `wait()`.
    
2. استدعاء `wait()` أو `notify()` من غير امتلاك Lock الخاص بنفس الـ Object.
    
3. الاعتقاد إن `notifyAll()` معناها إن كل الـ Threads هتشتغل فورًا.
    
4. الاعتقاد إن `sleep()` بتسيب الـ Lock.
    
5. الاعتقاد إن `interrupt()` بتقتل الـ Thread.
    
6. استخدام `volatile` بدل `synchronized` لحماية عملية مركبة زي `count++`.
    
7. افتراض إن Thread هتبدأ تنفيذ فورًا بعد `start()`.
    
8. افتراض إن `join()` بتبدأ Thread؛ هي بس بتخلي Thread الحالية تستنى انتهاء Thread تانية.
    

## **18. خريطة المرحلة التالتة**

#chatgpt-mermaid-_r_158_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI","Helvetica","Apple Color Emoji","Arial",sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_158_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_158_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_158_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_158_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_158_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_158_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_158_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_158_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_158_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_158_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_158_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_158_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_158_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI","Helvetica","Apple Color Emoji","Arial",sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_158_ p{margin:0;}#chatgpt-mermaid-_r_158_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI","Helvetica","Apple Color Emoji","Arial",sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_158_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_158_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_158_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_158_ .label text,#chatgpt-mermaid-_r_158_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_158_ .node rect,#chatgpt-mermaid-_r_158_ .node circle,#chatgpt-mermaid-_r_158_ .node ellipse,#chatgpt-mermaid-_r_158_ .node polygon,#chatgpt-mermaid-_r_158_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_158_ .rough-node .label text,#chatgpt-mermaid-_r_158_ .node .label text,#chatgpt-mermaid-_r_158_ .image-shape .label,#chatgpt-mermaid-_r_158_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_158_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_158_ .rough-node .label,#chatgpt-mermaid-_r_158_ .node .label,#chatgpt-mermaid-_r_158_ .image-shape .label,#chatgpt-mermaid-_r_158_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_158_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_158_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_158_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_158_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_158_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_158_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_158_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_158_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_158_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_158_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_158_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_158_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_158_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI","Helvetica","Apple Color Emoji","Arial",sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_158_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_158_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_158_ .icon-shape,#chatgpt-mermaid-_r_158_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_158_ .icon-shape p,#chatgpt-mermaid-_r_158_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_158_ .icon-shape .label rect,#chatgpt-mermaid-_r_158_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_158_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_158_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_158_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_158_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_158_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_158_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_158_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_158_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_158_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_158_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_158_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_158_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_158_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_158_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_158_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_158_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_158_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_158_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_158_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_158_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_158_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_158_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_158_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_158_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_158_ .node rect,#chatgpt-mermaid-_r_158_ .node circle,#chatgpt-mermaid-_r_158_ .node ellipse,#chatgpt-mermaid-_r_158_ .node polygon,#chatgpt-mermaid-_r_158_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_158_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_158_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2px,2px;}#chatgpt-mermaid-_r_158_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_158_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_158_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI","Helvetica","Apple Color Emoji","Arial",sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Shared DataVisibility ProblemvolatileProducer ConsumerQueueQueue condition?Consumer calls wait()Producer calls wait()Producer adds itemConsumer removes itemnotifyAll()Threads compete for LockRecheck condition usingwhileEmptyFull

## **19. اختبار المرحلة التالتة**

**اختبر نفسك**

0 / 7

**1****.** **هل volatile بتخلي count++ عملية Atomic؟**

أيوه

لأ

**2****.** **لما Thread تعمل wait() على Object، إيه اللي يحصل للـ Lock الخاص بالـ Object؟**

تحتفظ بيه

تسيبه

**3****.** **ليه بنستخدم while بدل if قبل wait()؟**

لإعادة فحص الشرط بعد الاستيقاظ

علشان نسرّع التنفيذ

**4****.** **هل notifyAll() معناها إن كل الـ Threads هتدخل تنفذ فورًا؟**

أيوه

لأ، لازم تتنافس على الـ Lock

**5****.** **هل sleep() بتسيب الـ Lock؟**

أيوه

لأ

**6****.** **إيه وظيفة join()؟**

تبدأ Thread جديدة

تخلي Thread تستنى Thread تانية تخلص

توقف كل الـ Threads

**7****.** **هل interrupt() معناها قتل Thread بالقوة؟**

أيوه

لأ، دي إشارة لازم الـ Thread تتعامل معاها

صحّح إجاباتي

# **كده خلصنا المراحل التلاتة 🎯**

**الخريطة الكبيرة للـ Java Multithreading:**

|المرحلة|الموضوعات|
|---|---|
|الأولى|Threads, Runnable, start, run, Daemon|
|الثانية|Synchronization, Locks, Race Conditions, Thread Safety|
|الثالثة|volatile, Producer–Consumer, wait, notify, Thread States, sleep, interrupt, join|

**نصيحتي في المراجعة:** أهم 4 موضوعات لازم تكون قادر تشرحهم من غير ما تبص في النوتس:

1. الفرق بين `synchronized` و`volatile`.
    
2. الفرق بين `wait()` و`sleep()`.
    
3. Producer–Consumer باستخدام `wait()` و`notifyAll()`.
    
4. حالات الـ Thread والفرق بين `BLOCKED` و`WAITING` و`TIMED_WAITING`.
    

وبكده عندك نوتس المراحل التلاتة كقاعدة مذاكرة على Obsidian.