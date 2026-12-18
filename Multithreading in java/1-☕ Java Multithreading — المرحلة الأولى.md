# **☕ Java Multithreading — المرحلة الأولى**

المرحلة 1 من 3

Fundamentals & Thread Creation

المصدر: سكريبت الحلقة المرفق — من البداية لحد Thread Creation و Runnable (حوالي 38 دقيقة).

هنبدأ من الصفر خالص. مش مطلوب تكون فاهم أي حاجة عن الـ Multithreading قبل ما تبدأ.

## **خريطة المراحل الثلاث**

عشان تبقى عارف إحنا رايحين فين:

|المرحلة|المحتوى|
|---|---|
|1|Multitasking, Process vs Thread, Main Thread, Daemon Threads, Thread Creation|
|2|Synchronization, Race Conditions, Locks, Synchronized Methods & Blocks|
|3|Thread States, Sleep, Wait, Notify, Interrupt وباقي المفاهيم الموجودة في السكريبت|

**النهارده المرحلة الأولى بس.** مش هنبدأ المرحلة التانية غير لما تقولي.

# **1. يعني إيه Multithreading؟**

خلينا نبدأ بسؤال بسيط:

تخيل إنك فاتح الكمبيوتر وعامل الآتي:

- فاتح Google Chrome.
    
- بتسمع أغاني على VLC.
    
- فاتح Microsoft Word.
    
- وبتحمل ملف من الإنترنت.
    

هل الكمبيوتر بيعمل حاجة واحدة ويستنى لما يخلص وبعدين يبدأ التانية؟

لأ طبعًا!

الكمبيوتر بيقدر يتعامل مع أكتر من مهمة في نفس الوقت، وده اللي بنسميه:

**Multitasking**

يعني تنفيذ أو إدارة أكتر من Task في نفس الفترة الزمنية.

بس هنا عندنا مفهومين لازم نفهمهم كويس جدًا.

## **1.1 Process-Based Multitasking**

يعني إيه Process؟

الـ Process هي برنامج شغال حاليًا على الجهاز.

خد بالك من الفرق:

- البرنامج Program: مجرد ملف أو تعليمات موجودة على الجهاز.
    
- الـ Process: نسخة من البرنامج بدأت تشتغل بالفعل وليها موارد وذاكرة خاصة بيها.
    

مثال:

لما تفتح:

- Google Chrome.
    
- Microsoft Word.
    
- VLC Media Player.
    

كل واحد منهم بيشتغل كـ Process.

[File:Debian 13 KDE - FOSS software showcase.png - Wikimedia Commons](https://images.openai.com/static-rsc-4/GpLM3msljby0JFBKKi5QE--in_jIaozfJcSv9kpY3OWYdF5oTFKxeIzJx1dDOIVBGWICUyH6gl86vRtB2zZ1tTEZ3BHblVHFuzbbHG_eJPHMa9udB_mtb6U3btZLb5UAUfnrYO5XiwrrxFuCnRisg2jY--2b2MvY1AK6LwdpSqM?purpose=inline)

[commons.wikimedia.org](https://commons.wikimedia.org/wiki/File%3ADebian_13_KDE_-_FOSS_software_showcase.png?utm_source=chatgpt.com)

يعني عندنا كذا برنامج شغال في نفس الوقت.

وده اسمه:

`Process-Based Multitasking`

**مثال من الحياة:**

تخيل إن عندك 3 موظفين، كل موظف شغال في مكتب مستقل، وكل واحد عنده أدواته وملفاته.

كل موظف بيمثل Process مستقلة.

## **1.2 Thread-Based Multitasking**

هنا بقى الموضوع مختلف شوية.

بدل ما نشغل أكتر من برنامج، إحنا عايزين نشغل أكتر من مهمة داخل نفس البرنامج.

تعالى ناخد مثال Microsoft Word.

[How to Spelling Check in Word - MS Word Tutorial](https://images.openai.com/static-rsc-4/GjW8VxIB5q8HK4uZdlNzd8kAbMfPHPNWcL9cmCvf1H51Z62PFlWRKqlIdb58AG3b3xgaNOalvt_uVL6Kob7SZHep-yVY1EQZ7GT_P0qCbZz_WnMe8LGUS-kTbswMrmwipFILLJBZP3HXvOQTj19jgPIjessSy8XJKpj95Unrauk?purpose=inline)

[sitesbay.com](https://www.sitesbay.com/word/word-spelling-and-grammar-check-ms-word?utm_source=chatgpt.com)

وأنت بتكتب في Word، فيه حاجات كتير بتحصل:

1. البرنامج بيعرض الكلام اللي بتكتبه على الشاشة.
    
2. بيعمل Spell Checking عشان يكتشف الأخطاء الإملائية.
    
3. ممكن يعمل AutoCorrect.
    
4. بيحفظ التغييرات أوتوماتيك.
    

كل دي مهام مختلفة بتحصل داخل نفس البرنامج.

هنا بنستخدم Threads عشان نقدر ندير المهام دي بشكل متزامن.

وده اسمه:

`Thread-Based Multitasking`

**مثال من الحياة:**

تخيل مطعم فيه مدير واحد للمطعم، لكن فيه:

- شيف بيجهز الأكل.
    
- موظف بياخد الطلبات.
    
- موظف بيجهز الفواتير.
    

كلهم بيشتغلوا داخل نفس المطعم، لكن كل واحد مسؤول عن مهمة.

المطعم كله يمثل Process، وكل موظف يمثل Thread بشكل تقريبي.

## **1.3 الفرق بين Process و Thread**

دي من أهم أسئلة الإنترفيو.

|Process|Thread|
|---|---|
|برنامج شغال|مسار تنفيذ داخل البرنامج|
|ليها مساحة ذاكرة مستقلة|بتشارك Threads نفس الـ Process في الذاكرة|
|إنشاء Process عادةً أثقل|إنشاء Thread عادةً أخف|
|التواصل بين Processes أعقد|التواصل بين Threads أسهل نسبيًا|
|كل Process معزولة نسبيًا|Threads ممكن تأثر على بيانات بعضها|

خلينا نفهم موضوع الذاكرة لأنه مهم جدًا.

[[CS] - 스레드(Thread)란 무엇인가? - Woojin’s Dev Blog](https://images.openai.com/static-rsc-4/hyBii_nZmDcnaAt1_kKOmq0Lg5MuA-1Jhurtc_jfkiWJNR0zXh_X8Har589i4RGEpxAKS3VWNej8DpF-_kbUHjaTlWPsMkNvwTQRzRTI0cRj0ADacqWHxzVQ8ommx9fnaZoFrSR1t_fbDDfyG97-lGwZ6u7ACP-dOV9A6QrDoto?purpose=inline)

[woojimmy.github.io](https://woojimmy.github.io/cs/1CS-thread/?utm_source=chatgpt.com)

لما يكون عندنا Process فيها 3 Threads:

- كلهم بيشاركوا نفس الـ Heap.
    
- كلهم بيقدروا يوصلوا للبيانات المشتركة.
    
- كلهم بيستخدموا نفس كود البرنامج.
    
- لكن كل Thread ليها Stack مستقلة وبيانات التنفيذ الخاصة بيها، زي الـ Local Variables والـ Call Stack.
    

**ليه ده مهم؟**

لأن مشاركة الذاكرة بتخلي التواصل بين الـ Threads سهل وسريع نسبيًا.

لكن في نفس الوقت بتعمل مشكلة خطيرة هنفهمها في المرحلة التانية اسمها:

`Race Condition`

خلي المصطلح ده في دماغك.

> [!IMPORTANT] نقطة مهمة  
> مش معنى إن الـ Threads بتشارك الذاكرة إن كل حاجة مشتركة بينها. كل Thread ليها Stack وExecution Context خاص بيها، لكن بتشارك موارد الـ Process زي الـ Heap.

### **1.4 Context Switching**

المحاضر ذكر مصطلح Context Switching.

يعني إيه؟

الـ CPU عنده قدرة محدودة على تنفيذ التعليمات، والـ Operating System بيقرر يدي وقت تنفيذ لأي Thread أو Process.

لما يوقف تنفيذ واحدة ويبدأ ينفذ واحدة تانية، بيحتاج يحفظ حالة الأولى ويسترجع حالة التانية.

العملية دي اسمها:

`Context Switching`

مثال:

- الـ CPU كان بينفذ Thread A.
    
- وقفها مؤقتًا.
    
- حفظ حالتها.
    
- بدأ ينفذ Thread B.
    

ليه التبديل بين Threads غالبًا أخف من التبديل بين Processes؟

لأن Threads الموجودة داخل نفس Process بتشارك مساحة الذاكرة والموارد، فمش محتاج تبديل كامل لسياق Process مختلف.

لكن خليك فاكر إن ده مش معناه إن Context Switching بين Threads مجاني أو دائمًا أسرع في كل الحالات.

# **2. ليه محتاجين Multithreading؟**

السؤال ده مهم جدًا:

ما دام البرنامج يقدر يشتغل عادي من غير Multithreading، ليه نستخدمها؟

خلينا ناخد مثالين من الحلقة.

## **2.1 مثال الـ Build**

تخيل إنك Developer وشغال على مشروع كبير.

عملت Build للمشروع، والعملية دي هتاخد 30 دقيقة.

هل هتفضل قاعد قدام الشاشة 30 دقيقة مستني؟

أكيد لأ.

ممكن أثناء الـ Build:

- تقرأ Documentation.
    
- تراجع كود تاني.
    
- تحضر Meeting.
    
- تعمل أي مهمة تانية.
    

ليه؟

لأنك مش محتاج تستنى المهمة الأولى تخلص عشان تبدأ المهمة التانية.

نفس الفكرة في الكمبيوتر.

## **2.2 مثال السخان**

تخيل إنك شغلت السخان عشان يسخن المياه، والموضوع هياخد 10 دقائق.

هل هتفضل واقف قدامه 10 دقائق من غير ما تعمل أي حاجة؟

لأ، ممكن في الوقت ده تجهز هدومك أو تقرأ الجورنال.

إنت استغليت وقت الانتظار في تنفيذ مهمة تانية.

الكمبيوتر بيواجه مواقف مشابهة.

مثلًا:

- مستني User Input.
    
- مستني قراءة بيانات من Disk.
    
- مستني Network Response.
    
- مستني عملية I/O تخلص.
    

بدل ما البرنامج يقعد مستني من غير ما يعمل أي حاجة مفيدة، ممكن Threads تانية تنفذ مهام أخرى.

## **2.3 Single Thread vs Multithreading**

خلينا نقارن.

**Single Thread**

تنفيذ المهام بالتتابع

Task A

Task B

Task C

لازم A تخلص قبل ما يبدأ تنفيذ B، وبعدها C.

**Multithreading**

أكثر من مسار تنفيذ داخل البرنامج

Thread A

تنفيذ مستقل

Thread B

تنفيذ مستقل

Thread C

تنفيذ مستقل

المهام ممكن تتداخل في التنفيذ أو تتنفذ بالتوازي حسب موارد الجهاز.

### **نقطة لازم نفرق فيها: Concurrency vs Parallelism**

المحاضر استخدم كلمة Parallel بشكل عام، لكن فيه فرق مهم:

**Concurrency (التزامن):**

يعني عندك أكثر من مهمة بتتقدم خلال نفس الفترة، حتى لو الـ CPU بينقل التنفيذ بينهم بسرعة.

**Parallelism (التوازي الحقيقي):**

يعني مهمتين أو أكثر بيتنفذوا فعليًا في نفس اللحظة على أكثر من CPU Core.

[Concurrency vs. Parallelism, Processes vs. Threads, Building Thread-Safe Systems | by Alina Kovtun✨ | Women in Technology | Mar, 2026 | Medium](https://images.openai.com/static-rsc-4/0QXoOSqi9m4xNIPjqgMOT0FNfWt-oGgrkeLZY6PvfpmChwWMYjyPS5LKNfhSaPTkTQEBqQJ52Pxdief6NbitCa-wChqm6-I7_4RGkJmZv_0f8nCAma4DNDI94Thpqmoe5D3FFY88XfKCGkeeRD-WAlr8Zk2jClZtPwOxfwv5lCc?purpose=inline)

[medium.com](https://medium.com/%40akovtun/concurrency-parallelism-processes-threads-thread-safe-systems-1d4e7d351824?utm_source=chatgpt.com)

مثال:

- Single Core: ممكن ينفذ Thread A وبعدها B وبعدها يرجع لـ A بسرعة جدًا، وده Concurrency.
    
- Multi Core: ممكن Core 1 ينفذ A وCore 2 ينفذ B في نفس اللحظة، وده Parallelism.
    

> [!TIP] احفظ دي  
> Multithreading لا تعني بالضرورة إن كل الـ Threads بتشتغل في نفس اللحظة. ممكن تكون Concurrent من غير Parallelism حقيقي.

# **3. يعني إيه Thread في Java؟**

وصلنا للمفهوم الأساسي.

تعريف المحاضر للـ Thread:

> An independent sequential path of execution within a program.

تعالى نفك الجملة.

- Independent: ليها مسار تنفيذ مستقل.
    
- Sequential: التعليمات داخل الـ Thread بتتنفذ بالترتيب.
    
- Path of Execution: مسار تنفيذ التعليمات.
    

يعني ببساطة:

**الـ Thread هي مسار تنفيذ مستقل داخل البرنامج، بيقدر ينفذ مجموعة تعليمات خاصة بيه.**

## **3.1 هل الـ Main Method بتشتغل داخل Thread؟**

أيوه!

ودي من أهم المعلومات في المرحلة دي.

إنت لما بتكتب برنامج Java عادي:

```
public class Main {

    public static void main(String[] args) {

        System.out.println("Hello");

        System.out.println("Java");

        System.out.println("World");
    }
}
```

ممكن تكون فاكر إن البرنامج بيتنفذ مباشرة من الـ Main Method.

لكن الحقيقة إن الـ JVM بتنشئ Thread اسمها:

`main`

والـ Thread دي هي اللي بتنفذ تعليمات الـ Main Method.

يعني عندنا بالفعل Thread حتى لو إحنا معملناش أي Thread بنفسنا.

**Java Program**

**JVM**

**Main Thread**

تنفذ تعليمات main()

Statement 1

Statement 2

Statement 3

طيب، لو عايزين نعمل Threads إضافية، هننشئها بنفسنا باستخدام Java.

وده اللي هنتعلمه بعد شوية.

## **3.2 هل كل Thread بتنّفذ التعليمات بالترتيب؟**

أيوه، داخل نفس الـ Thread.

مثلًا:

```
public void run() {

    System.out.println("A");

    System.out.println("B");

    System.out.println("C");
}
```

الـ Thread دي هتنفذ A ثم B ثم C.

لكن لو عندك Thread تانية بتشتغل في نفس الوقت، مش شرط تخلص الأولى قبل ما التانية تبدأ.

وده سبب إن ترتيب الـ Output ممكن يتغير من تشغيل للتاني.

# **4. Main Thread**

خلينا نتعمق فيها شوية.

المحاضر وضح إن الـ Main Thread بتتعمل تلقائيًا بواسطة الـ JVM.

يعني مش محتاج تعمل:

```
Thread main = new Thread();
```

عشان تبدأ البرنامج.

الـ Main Thread موجودة بالفعل.

## **4.1 إزاي نعرف اسم الـ Thread الحالية؟**

Java وفرت لنا Method اسمها:

`Thread.currentThread()`

دي Static Method بترجع الـ Thread اللي بتنفذ الكود الحالي.

خلينا نجرب:

```
public class Main {

    public static void main(String[] args) {

        Thread t = Thread.currentThread();

        System.out.println(t);
    }
}
```

ممكن تشوف Output قريب من ده:

```
Thread[main,5,main]
```

خلينا نفهمه:

|الجزء|معناه|
|---|---|
|main|اسم الـ Thread|
|5|الـ Priority|
|main|اسم الـ Thread Group|

هنشرح الـ Priority والـ Thread Group لما نحتاجهم في المراحل اللاحقة.

ولو عايز الاسم فقط:

```
System.out.println(
    Thread.currentThread().getName()
);
```

Output:

```
main
```

ولو عايز تغير اسم Thread:

```
Thread.currentThread().setName("MyMainThread");
```

كده غيرت اسم الـ Main Thread.

> [!NOTE]  
> `currentThread()` بترجع الـ Thread اللي الكود شغال جواها حاليًا، مش بالضرورة الـ Main Thread.

# **5. User Threads vs Daemon Threads**

دي نقطة مهمة جدًا وممكن تتسأل في الإنترفيو.

في Java عندنا نوعين مشهورين من الـ Threads من حيث تأثيرهم على استمرار البرنامج.

## **5.1 User Thread**

دي الـ Thread العادية اللي البرنامج بيعتمد عليها لتنفيذ شغله.

الـ Main Thread نفسها تعتبر User Thread.

وأي Thread جديدة بنعملها بشكل طبيعي بتكون User Thread افتراضيًا، طالما ما غيرناش نوعها.

مثال:

```
Thread t = new Thread(() -> {

    System.out.println("Working...");

});

t.start();
```

الـ Thread دي User Thread.

## **5.2 Daemon Thread**

دي Thread بتشتغل في الخلفية لخدمة الـ User Threads.

أمثلة تقريبية على استخدامات الخلفية:

- بعض أعمال المراقبة.
    
- بعض مهام التنظيف.
    
- بعض خدمات الـ Runtime.
    

الفكرة الأساسية:

**الـ Daemon Thread مش بتمنع الـ JVM من إنهاء البرنامج.**

يعني إيه الكلام ده؟

تخيل عندنا:

- Main Thread.
    
- User Thread 1.
    
- User Thread 2.
    
- Daemon Thread 1.
    

لو الـ Main خلصت، لكن User Thread 1 و2 لسه شغالين، البرنامج هيفضل شغال.

لكن لما كل الـ User Threads تخلص، الـ JVM تقدر تنهي البرنامج حتى لو الـ Daemon Thread لسه شغالة.

**مثال توضيحي**

**Main Thread**

User

**Thread 1**

User

**Thread 2**

User

**Background Thread**

Daemon

كل الـ User Threads خلصت؟

الـ JVM ممكن تنهي البرنامج، حتى لو الـ Daemon لسه شغالة.

## **5.3 إزاي نحول Thread إلى Daemon؟**

عندنا Method اسمها:

`setDaemon(true)`

مثال:

```
public class Main {

    public static void main(String[] args) {

        Thread t = new Thread(() -> {

            while (true) {

                System.out.println("Daemon is working");

            }

        });

        t.setDaemon(true);

        t.start();
    }
}
```

هنا حصل إيه؟

1. عملنا Thread جديدة.
    
2. استخدمنا `setDaemon(true)` عشان نخليها Daemon.
    
3. استخدمنا `start()` عشان نشغلها.
    

**مهم جدًا:** لازم تستدعي `setDaemon()` قبل `start()`.

لو حاولت تغير النوع بعد ما الـ Thread بدأت، Java هترمي `IllegalThreadStateException`.

ولو عايز تتأكد من نوعها:

```
System.out.println(t.isDaemon());
```

هترجع:

```
true
```

ولو عملت:

```
t.setDaemon(false);
```

هترجع Thread عادية User Thread.

> [!WARNING] تحذير مهم  
> الـ Daemon Thread ممكن تتوقف فجأة عند انتهاء الـ JVM. متستخدمهاش في مهمة لازم تضمن إنها تخلص، زي حفظ بيانات مهمة أو إتمام عملية مالية.

# **6. إنشاء Threads في Java**

وصلنا لأول جزء عملي مهم.

المحاضر قال إن عندنا طريقتين أساسيتين لإنشاء Thread باستخدام الـ Thread API التقليدية.

1. Extending Thread Class.
    
2. Implementing Runnable Interface.
    

هنفهم الاتنين، وبعد كده هنفهم ليه Runnable غالبًا الاختيار الأفضل.

## **6.1 الطريقة الأولى: Extending Thread Class**

يعني إيه Extending؟

يعني نعمل Class جديدة ترث من Class موجودة.

زي ما اتعلمنا في OOP:

```
class Child extends Parent {
}
```

في حالتنا هنورث من:

`java.lang.Thread`

### **أول خطوة: إنشاء Class**

```
class MyThread extends Thread {

}
```

كده عملنا Class اسمها MyThread بترث من Thread.

### **ثاني خطوة: Override للـ run()**

الـ Thread Class فيها Method اسمها:

`run()`

إحنا بنعمل Override ليها عشان نحدد الكود اللي الـ Thread الجديدة هتنفذه.

```
class MyThread extends Thread {

    @Override
    public void run() {

        for (int i = 0; i < 5; i++) {

            System.out.println(i);

        }

    }
}
```

تعالى نفهم كل حاجة:

|الكود|وظيفته|
|---|---|
|`extends Thread`|وراثة الـ Thread Class|
|`@Override`|توضيح إننا بنعمل Override|
|`public void run()`|المكان اللي هنكتب فيه شغل الـ Thread|
|`for`|تكرار تنفيذ المهمة|
|`System.out.println(i)`|طباعة قيمة i|

### **ثالث خطوة: إنشاء Object وتشغيل Thread**

```
public class Main {

    public static void main(String[] args) {

        MyThread t = new MyThread();

        t.start();

    }
}
```

هنا عندنا حاجتين مهمين جدًا:

- `new MyThread()` بتعمل Object من الـ Class بتاعتنا.
    
- `t.start()` بتطلب بدء Thread جديدة.
    

ركز معايا بقى في الفرق الجاي.

## **6.2 الفرق بين start() و run()**

دي من أهم النقاط في Multithreading كلها.

### **start()**

لما تنادي:

```
t.start();
```

إنت بتطلب من الـ JVM بدء مسار تنفيذ جديد.

الـ JVM بتقوم بإدارة وجدولة الـ Thread، ولما يبدأ تنفيذها، بيتم استدعاء `run()` تلقائيًا.

يعني:

`start()` → يبدأ Thread جديدة → تنفيذ `run()` داخلها.

### **run()**

لو كتبت:

```
t.run();
```

إنت كده بتستدعي Method عادية.

مش بتنشئ Thread جديدة!

الكود هيتنفذ في الـ Thread الحالية اللي استدعت `run()`.

خلينا نشوف الفرق بمثال واضح.

```
class MyThread extends Thread {

    @Override
    public void run() {

        System.out.println(
            Thread.currentThread().getName()
        );

    }
}
```

نجرب `start()`:

```
public class Main {

    public static void main(String[] args) {

        MyThread t = new MyThread();

        t.start();

    }
}
```

Output:

```
Thread-0
```

ليه؟

لأن الكود اتنفذ في Thread جديدة.

طيب نجرب `run()`:

```
public class Main {

    public static void main(String[] args) {

        MyThread t = new MyThread();

        t.run();

    }
}
```

Output:

```
main
```

ليه؟

لأننا استدعينا `run()` من الـ Main Thread نفسها.

**الفرق بصريًا**

start()

Main Thread

`t.start()`

**New Thread**

`run()`

تم إنشاء مسار تنفيذ جديد.

run()

Main Thread

`t.run()`

**تنفيذ داخل Main Thread**

`run()`

لم يتم إنشاء Thread جديدة.

> [!DANGER] قاعدة ذهبية  
> لو عايز تعمل Multithreading حقيقية باستخدام Thread Object، استخدم `start()` مش `run()`.

### **6.3 هل start() بتنفذ الكود فورًا؟**

مش بالضرورة.

دي نقطة مهمة جدًا في السكريبت.

لما تنادي `start()`، الـ Method بترجع بسرعة، لكن مش شرط الـ Thread الجديدة تبدأ تنفيذها في نفس اللحظة.

الـ JVM بتدخلها في عملية الجدولة، والـ Scheduler بيحدد إمتى تاخد فرصة تنفيذ على الـ CPU.

يعني لو كتبت:

```
public class Main {

    public static void main(String[] args) {

        MyThread t = new MyThread();

        System.out.println("Main Starting");

        t.start();

        System.out.println("Main Exiting");

    }
}
```

ممكن تشوف:

```
Main Starting
Main Exiting
0
1
2
3
4
```

وممكن تشوف:

```
Main Starting
0
1
Main Exiting
2
3
4
```

وممكن ترتيب تاني.

ليه؟

لأن عندنا مسارين تنفيذ مستقلين:

- Main Thread.
    
- MyThread.
    

والـ Scheduler بيحدد ترتيب حصولهم على وقت الـ CPU.

**ممنوع تعتمد على ترتيب معين في الـ Output إلا لو استخدمت وسيلة صريحة لتنظيم التنفيذ.**

# **7. Parent Thread و Child Thread**

المحاضر شرح مفهوم الـ Parent و Child Threads.

خلينا نفهمه.

لو الـ Main Thread أنشأت Thread جديدة:

```
MyThread t = new MyThread();

t.start();
```

ممكن نقول بشكل وصفي إن:

- Main هي الـ Parent.
    
- MyThread هي الـ Child.
    

ولو الـ MyThread نفسها أنشأت Thread تالتة، يبقى هي الـ Parent بالنسبة للـ Thread التالتة.

**Main Thread**

Parent

**Thread A**

Child of Main

**Thread B**

Child of Thread A

ملحوظة: دي علاقة وصفية بتوضح مين أنشأ مين، مش معناها إن الـ Child لازم تستنى الـ Parent أو تموت لما الـ Parent تخلص.

# **8. الطريقة الثانية: Implementing Runnable Interface**

دلوقتي هنشوف طريقة تانية.

بدل ما نعمل:

```
class MyThread extends Thread
```

هنعمل:

```
class MyTask implements Runnable
```

بس قبل ما نكتب الكود، لازم نفهم Runnable نفسها.

## **8.1 يعني إيه Runnable؟**

`Runnable` هي Interface موجودة في Java داخل:

`java.lang`

وفيها Abstract Method واحدة أساسية:

```
public void run();
```

يعني أي Class تعمل Implements لـ Runnable لازم تقدم Implementation للـ `run()`.

مثال:

```
class MyTask implements Runnable {

    @Override
    public void run() {

        for (int i = 0; i < 5; i++) {

            System.out.println(i);

        }

    }
}
```

هنا إحنا عملنا إيه؟

إحنا أنشأنا Task أو مهمة عايزين تتنفذ.

لكن خد بالك:

**إنك تعمل Object من MyTask مش معناه إنك أنشأت Thread جديدة.**

دي نقطة لازم تثبت.

إحنا لسه محتاجين Thread Object.

## **8.2 إزاي نشغل Runnable؟**

بنبعت الـ Runnable Object للـ Thread Constructor.

```
public class Main {

    public static void main(String[] args) {

        MyTask task = new MyTask();

        Thread t = new Thread(task);

        t.start();

    }
}
```

تعالى نفهم الخطوات:

1. `new MyTask()` أنشأنا المهمة.
    
2. `new Thread(task)` أنشأنا Thread وبعتنا لها المهمة اللي هتنفذها.
    
3. `t.start()` طلبنا بدء Thread جديدة.
    
4. لما الـ Thread تبدأ، هتنفذ `run()` الموجودة داخل MyTask.
    

**Runnable Workflow**

**MyTask Object**

يحتوي على المهمة run()

تمريره إلى Constructor

**Thread Object**

مسؤولة عن تنفيذ المهمة في Thread جديدة

**start()**

**run()**

## **8.3 ليه Thread Class بتقبل Runnable؟**

سؤال حلو جدًا.

المحاضر وقف عند النقطة دي في الحلقة.

لما تفتح Thread Class هتلاقي إنها هي نفسها بتعمل Implements لـ Runnable.

بالتالي Thread Class عندها `run()`.

لكن فيه حاجة مهمة:

الـ Thread Object ممكن تستقبل Runnable Object في الـ Constructor.

مثال:

```
Thread t = new Thread(task);
```

في التصميم المعتاد، الـ Thread بتحتفظ بالـ Runnable اللي استلمتها، وعند تنفيذ `run()` بتشغّل مهمة الـ Runnable دي.

يعني عندنا فصل بين حاجتين:

- Thread: مسؤولة عن إدارة مسار التنفيذ.
    
- Runnable: مسؤولة عن وصف المهمة اللي هتتنفذ.
    

وده فصل مهم جدًا في التصميم.

# **9. ليه Runnable أفضل من Extending Thread؟**

سؤال مشهور جدًا في الإنترفيو.

خلينا نراجع OOP الأول.

في Java، الـ Class تقدر تعمل:

- Extend لـ Class واحدة فقط.
    
- Implement لأكثر من Interface.
    

يعني Multiple Inheritance من Classes مش مسموح بيها.

تخيل عندك Class اسمها Employee، وعايزها تورث من Person، وفي نفس الوقت تعمل Thread.

لو اخترت Extending Thread:

```
class Employee extends Thread {
}
```

كده استخدمت الوراثة الوحيدة المتاحة ليك.

مش هتقدر تعمل:

```
class Employee extends Person, Thread {
}
```

ده غير مسموح في Java.

لكن مع Runnable:

```
class Employee extends Person implements Runnable {

    @Override
    public void run() {

        System.out.println("Working...");

    }
}
```

كده قدرت:

- تورث من Person.
    
- وتنفذ Runnable.
    
- وتفضل عندك حرية تصميم أكبر.
    

**عشان كده بنفضل Runnable في معظم الحالات بدل ما نورث من Thread.**

|Extending Thread|Implementing Runnable|
|---|---|
|بتورث من Thread|بتنفذ Runnable|
|بتستهلك الوراثة الوحيدة|مش بتستهلك الوراثة|
|بتربط المهمة بالـ Thread Class|بتفصل المهمة عن Thread|
|أقل مرونة|أكثر مرونة|

> [!TIP] إجابة الإنترفيو  
> We generally prefer implementing Runnable over extending Thread because Java supports single class inheritance, while a class can implement multiple interfaces. Runnable also separates the task from the execution mechanism.

# **10. Lambda Expression مع Runnable**

المحاضر قال إننا هنستخدم Lambda كتير في كتابة Threads.

طيب ليه؟

لأن Runnable تعتبر Functional Interface.

يعني Interface فيها Abstract Method واحدة فقط.

والـ Abstract Method عندنا هي:

```
void run();
```

بالتالي نقدر نستخدم Lambda بدل ما نعمل Class كاملة.

بدل الكود ده:

```
class MyTask implements Runnable {

    @Override
    public void run() {

        System.out.println("Hello");

    }
}
```

نقدر نكتب:

```
Runnable task = () -> {

    System.out.println("Hello");

};
```

ونشغلها:

```
public class Main {

    public static void main(String[] args) {

        Runnable task = () -> {

            System.out.println("Hello from Thread");

        };

        Thread t = new Thread(task);

        t.start();

    }
}
```

أو نختصر أكتر:

```
Thread t = new Thread(() -> {

    System.out.println("Hello from Thread");

});

t.start();
```

خلينا نفهم Lambda دي:

```
() -> {
    System.out.println("Hello");
}
```

|الجزء|معناه|
|---|---|
|`()`|Parameters|
|`->`|Lambda Operator|
|`{}`|الكود اللي هيتنفذ|

ليه الأقواس فاضية؟

لأن `run()` مفيهاش Parameters.

**خد بالك:** الـ Lambda مش Thread بحد ذاتها. هي Implementation للـ Runnable، ولسه بنحتاج Thread Object و`start()` عشان ننشئ مسار تنفيذ جديد.

# **11. فهم أعمق: إيه اللي بيحصل داخل Thread Class؟**

المحاضر دخل في Implementation الـ Thread Class عشان يوضح ليه فيه طريقتين لإنشاء Thread.

خلينا نفهم الفكرة من غير ما نحفظ تفاصيل داخلية مش محتاجينها في شغلنا اليومي.

عندنا:

```
Thread t = new Thread(task);
```

الـ Thread بتحتفظ بالـ Runnable اللي بعتناه ليها.

ولما يتم تنفيذ `run()`، بتستدعي مهمة الـ Runnable.

يعني:

```
Thread Object
     |
     v
Runnable Object
     |
     v
run()
     |
     v
Your Task Code
```

طيب لو عملنا:

```
Thread t = new Thread();
```

من غير ما نمرر Runnable؟

ساعتها مفيش Task مخصصة اتبعتت للـ Thread.

ولو استدعيت `run()` على Thread العادية دي، مش هتلاقي كود مهم يتنفذ.

أما لو ورثت من Thread وعملت Override للـ `run()`، فـ Java هتستخدم الـ Implementation اللي إنت كتبتها بسبب Method Overriding.

> [!NOTE] نقطة تقنية  
> المحاضر شرح تفاصيل داخلية مثل `target` داخل Thread Class. دي تفاصيل Implementation وليست API contract لازم تعتمد عليه في كل إصدار Java. المهم نفهم التصميم: إما تمرير Runnable، أو Override لـ run().

# **12. Thread Naming**

المحاضر شرح كمان إزاي نسمي الـ Threads.

وده مفيد جدًا في Debugging، خصوصًا لما يكون عندك عشرات الـ Threads شغالة.

## **الطريقة الأولى: تمرير الاسم للـ Constructor**

```
Runnable task = () -> {

    System.out.println(
        Thread.currentThread().getName()
    );

};

Thread t = new Thread(task, "MyWorker");

t.start();
```

Output:

```
MyWorker
```

## **الطريقة الثانية: setName()**

```
Thread t = new Thread(task);

t.setName("DownloadThread");

t.start();
```

## **الطريقة الثالثة: getName()**

```
System.out.println(t.getName());
```

بترجع اسم الـ Thread.

# **13. مثال عملي شامل على المرحلة الأولى**

دلوقتي عايزك تشوف كل الأفكار اللي اتعلمناها في مثال واحد.

هنعمل برنامج فيه:

- Main Thread.
    
- Thread جديدة باستخدام Runnable.
    
- Thread جديدة باستخدام Lambda.
    
- Thread باسم مخصص.
    
- Daemon Thread.
    

```

public class Main {

    public static void main(String[] args) {

        // Main Thread
        System.out.println(
            "Main: " + Thread.currentThread().getName()
        );

        // First Thread using Runnable
        Runnable task1 = () -> {

            for (int i = 1; i <= 3; i++) {

                System.out.println(
                    Thread.currentThread().getName()
                    + " : " + i
                );

            }

        };

        Thread t1 = new Thread(task1, "Worker-1");

        // Second Thread using Lambda
        Thread t2 = new Thread(() -> {

            for (int i = 1; i <= 3; i++) {

                System.out.println(
                    Thread.currentThread().getName()
                    + " : " + i
                );

            }

        }, "Worker-2");

        // Daemon Thread
        Thread t3 = new Thread(() -> {

            while (true) {

                System.out.println("Daemon working...");

            }

        }, "Background");

        t3.setDaemon(true);

        // Start Threads
        t1.start();
        t2.start();
        t3.start();

        System.out.println("Main Finished");
    }
}
```

**إيه اللي ممكن يحصل؟**

1. الـ JVM تبدأ Main Thread.
    
2. نعمل Runnable Task.
    
3. ننشئ Worker-1.
    
4. ننشئ Worker-2.
    
5. ننشئ Background Thread ونحولها Daemon.
    
6. نبدأ الـ Threads الثلاثة.
    
7. الـ Main Thread ممكن تخلص قبلهم.
    
8. البرنامج يفضل شغال طول ما فيه User Threads شغالة.
    
9. لما كل الـ User Threads تخلص، الـ JVM مش مطالبة تستنى الـ Daemon.
    

ملحوظة: الـ Daemon هنا بتطبع باستمرار، وده مثال تعليمي فقط. في تطبيق حقيقي لازم يكون عندك طريقة مناسبة لإيقاف مهام الخلفية.

# **14. معلومات مهمة لازم تثبت قبل ما نكمل**

فيه شوية تفاصيل صغيرة لكن مهمة جدًا:

### **14.1 هل ينفع أشغل نفس Thread مرتين؟**

لأ!

```
Thread t = new Thread(() -> {
    System.out.println("Hello");
});

t.start();

t.start(); // Error!
```

المرة التانية هتعمل:

`IllegalThreadStateException`

ليه؟

لأن الـ Thread Object الواحدة مينفعش تبدأ أكتر من مرة.

لو محتاج تنفذ نفس المهمة تاني، أنشئ Thread Object جديدة.

### **14.2 هل إنشاء Runnable معناه إنشاء Thread؟**

لأ.

```
Runnable task = () -> {
    System.out.println("Hello");
};
```

ده مجرد تعريف للمهمة.

إنما:

```
Thread t = new Thread(task);
```

هنا أنشأنا Thread Object.

وأخيرًا:

```
t.start();
```

هنا طلبنا بدء مسار تنفيذ جديد.

### **14.3 هل Main Thread لما تخلص البرنامج لازم يقفل؟**

لأ.

طالما فيه User Threads شغالة، الـ JVM مش هتنهي البرنامج لمجرد إن Main Thread خلصت.

لكن الـ Daemon Threads مش بتمنع انتهاء البرنامج.

# **15. ملخص المرحلة الأولى — Obsidian Notes**

## **Java Multithreading — Part 1**

Completed Topics

**المفاهيم الأساسية**

- Multitasking
    
- Process-Based Multitasking
    
- Thread-Based Multitasking
    
- Process vs Thread
    
- Context Switching
    
- Concurrency vs Parallelism
    
- Why Multithreading?
    
- Thread Definition
    
- Main Thread
    
- User Threads
    
- Daemon Threads
    
- Parent & Child Threads  
    **إنشاء Threads**
    
- Extending Thread
    
- Overriding run()
    
- start() vs run()
    
- Implementing Runnable
    
- Runnable vs Thread
    
- Lambda Expressions
    
- Thread Naming
    
- currentThread()
    
- setDaemon()
    
- isDaemon()
    
- Thread Lifecycle: Initial introduction
    

## **أهم العلاقات اللي لازم تكون فاهمها**

#chatgpt-mermaid-_r_iu_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI","Helvetica","Apple Color Emoji","Arial",sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_iu_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_iu_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_iu_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_iu_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_iu_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_iu_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_iu_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_iu_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_iu_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_iu_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_iu_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_iu_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_iu_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI","Helvetica","Apple Color Emoji","Arial",sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_iu_ p{margin:0;}#chatgpt-mermaid-_r_iu_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI","Helvetica","Apple Color Emoji","Arial",sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_iu_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_iu_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_iu_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_iu_ .label text,#chatgpt-mermaid-_r_iu_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_iu_ .node rect,#chatgpt-mermaid-_r_iu_ .node circle,#chatgpt-mermaid-_r_iu_ .node ellipse,#chatgpt-mermaid-_r_iu_ .node polygon,#chatgpt-mermaid-_r_iu_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_iu_ .rough-node .label text,#chatgpt-mermaid-_r_iu_ .node .label text,#chatgpt-mermaid-_r_iu_ .image-shape .label,#chatgpt-mermaid-_r_iu_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_iu_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_iu_ .rough-node .label,#chatgpt-mermaid-_r_iu_ .node .label,#chatgpt-mermaid-_r_iu_ .image-shape .label,#chatgpt-mermaid-_r_iu_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_iu_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_iu_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_iu_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_iu_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_iu_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_iu_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_iu_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_iu_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_iu_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_iu_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_iu_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_iu_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_iu_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI","Helvetica","Apple Color Emoji","Arial",sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_iu_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_iu_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_iu_ .icon-shape,#chatgpt-mermaid-_r_iu_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_iu_ .icon-shape p,#chatgpt-mermaid-_r_iu_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_iu_ .icon-shape .label rect,#chatgpt-mermaid-_r_iu_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_iu_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_iu_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_iu_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_iu_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_iu_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_iu_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_iu_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_iu_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_iu_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_iu_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_iu_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_iu_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_iu_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_iu_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_iu_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_iu_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_iu_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_iu_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_iu_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_iu_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_iu_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_iu_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_iu_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_iu_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_iu_ .node rect,#chatgpt-mermaid-_r_iu_ .node circle,#chatgpt-mermaid-_r_iu_ .node ellipse,#chatgpt-mermaid-_r_iu_ .node polygon,#chatgpt-mermaid-_r_iu_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_iu_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_iu_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2px,2px;}#chatgpt-mermaid-_r_iu_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_iu_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_iu_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI","Helvetica","Apple Color Emoji","Arial",sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Java MultithreadingMultitaskingProcess BasedThread BasedThreadMain ThreadCustom ThreadsExtending ThreadImplementing RunnableLambda ExpressionUser ThreadDaemon ThreadstartNew Execution Path

# **16. اختبر فهمك قبل المرحلة الثانية**

عايزك تجرب تجاوب على الأسئلة دي من غير ما ترجع للشرح.

**Quick Knowledge Check**

0/5 answered

**1****.** **إيه الفرق الأساسي بين Process و Thread؟**

الـ Process والـ Thread نفس الحاجة

الـ Process برنامج شغال والـ Thread مسار تنفيذ داخله

الـ Thread بتحتوي على عدة Processes

**2****.** **لو استدعيت t.run() مباشرة، إيه اللي يحصل؟**

يتم إنشاء Thread جديدة

الـ JVM تشغل Thread بالتوازي

الكود يتنفذ في الـ Thread الحالية

**3****.** **ليه Runnable غالبًا أفضل من Extending Thread؟**

لأنها أسرع دائمًا

لأنها بتحافظ على مرونة الوراثة في Java

لأنها بتنشئ Thread تلقائيًا

**4****.** **إمتى الـ JVM ممكن تنهي البرنامج رغم وجود Daemon Thread شغالة؟**

لما كل User Threads تخلص

لما Main Thread تخلص فقط

لما أي Thread تعمل Sleep

**5****.** **هل start() بتضمن إن الـ Thread هتشتغل فورًا؟**

أيوه دائمًا

لأ، التنفيذ بيخضع للجدولة

بتستنى لحد ما Main تخلص

صحح إجاباتي

**كده المرحلة الأولى خلصت.** ❤️

عايزك تركز خصوصًا على الفرق بين `start()` و`run()`، والفرق بين `Thread` و`Runnable`، لأن دول أساس كل اللي جاي.

مش هبعت المرحلة الثانية غير لما تقولي بنفسك: **يلا المرحلة التانية**. 🔥