
نبدأ بأول Topic عندنا.

High Priority

Interview Preparation

## **1. قبل ما نفهم CAP، محتاجين نفهم المشكلة**

تخيل إن عندك E-commerce Application زي Amazon.

وعندك مستخدمين من دول مختلفة، وعدد المستخدمين كبير جدًا.

بدل ما يكون عندك Database واحدة، قررت تعمل Distributed System، يعني توزع الـ Data على أكتر من Server.

مثلاً:
![[Pasted image 20261220162426.png]]

ليه نعمل كده؟

- **Scalability:** نقدر نتعامل مع عدد أكبر من المستخدمين.
    
- **High Availability:** لو Server وقع، باقي الـ Servers تقدر تكمل.
    
- **Fault Tolerance:** النظام يقدر يتحمل بعض الأعطال.
    
- **Performance:** نوزع الـ Requests على أكتر من Node.
    

لكن هنا ظهرت مشكلة مهمة جدًا.

تخيل إن عندك 3 Database Nodes، وكلهم المفروض يحتفظوا بنسخة من نفس الـ Data.

لو المستخدم اشترى Product، محتاجين نعمل Update للـ Data على الـ Nodes المختلفة.

طيب إيه اللي يحصل لو الاتصال بين الـ Nodes انقطع؟

هنا بنوصل إلى CAP Theorem.

## **2. What is CAP Theorem?**

**CAP Theorem** هي نظرية بتقول إن Distributed Data Store لا يمكنه ضمان الثلاث خصائص التالية معًا أثناء حدوث Network Partition:

1. Consistency
    
2. Availability
    
3. Partition Tolerance
    

خلينا نفهم كل واحدة لوحدها.

### **A. Consistency (C)**

معناها إن أي Client يعمل Read يحصل على أحدث قيمة تم تأكيد كتابتها، وفقًا للـ Consistency Guarantee المقصود.

مثال:

عندنا Bank Account رصيده 1000 EGP.

```
Initial Balance = 1000 EGP
```

المستخدم عمل Withdrawal بقيمة 200 EGP.

```
New Balance = 800 EGP
```

لو عملنا Read من أي Node بعد تأكيد العملية، المفروض نشوف:

```
Balance = 800 EGP
```

مش:

```
Balance = 1000 EGP
```

لو رجعنا القيمة القديمة بعد تأكيد الـ Update، يبقى إحنا مش محققين Strong Consistency.

**مثال على Consistency**

**Node 1**

# **800**

Latest value

**Node 2**

# **800**

Latest value

**Node 3**

# **800**

Latest value

Consistent

كل الـ Nodes بتعرض نفس أحدث قيمة مؤكدة.

**خلي بالك:** Consistency هنا في CAP معناها Distributed Data Consistency، مش ACID Consistency. ودي نقطة مهمة جدًا في الـ Interview.

### **B. Availability (A)**

معناها إن كل Request يوصل إلى Node غير معطلة، لازم يحصل على Response.

سواء كانت العملية Read أو Write، النظام يرد على الطلب بدل ما يرفضه بسبب عدم قدرته على التواصل مع باقي الـ Nodes.

مثال:

عندك 3 Nodes:

- Node 1 شغالة.
    
- Node 2 شغالة.
    
- Node 3 شغالة.
    

حصل Network Problem وخلى Node 1 مش قادرة تتواصل مع Node 2 وNode 3.

لو المستخدم بعت Request إلى Node 1، هل Node 1 هترد عليه؟

لو النظام اختار Availability، ممكن ترد باستخدام البيانات المتاحة عندها، حتى لو البيانات قديمة.

يعني ممكن يحصل:

```
Node 1: Balance = 1000
Node 2: Balance = 800
Node 3: Balance = 800
```

النظام لسه بيستقبل Requests، لكن ممكن يرجع Data قديمة.

وده معناه إننا ضحينا بالـ Strong Consistency لصالح Availability أثناء الـ Partition.

### **C. Partition Tolerance (P)**

دي من أهم النقاط في CAP.

معناها إن النظام يقدر يستمر في العمل رغم حدوث Network Partition.

يعني إيه Network Partition؟

تخيل إن عندك Distributed System فيه 3 Nodes، وفجأة حصل Network Failure منع بعض الـ Nodes من التواصل مع بعض.


الـ Nodes نفسها ممكن تكون شغالة، لكن الاتصال بينهم مقطوع.
![[Pasted image 20261220162506.png]]

ودي نقطة مهمة:

**Network Partition مش معناها إن الـ Server وقع، ممكن يكون الـ Server شغال لكن مش قادر يتواصل مع باقي الـ Servers.**

## **3. The CAP Trade-off**

دلوقتي فهمنا الثلاث خصائص.

السؤال المهم:

هل ممكن نحقق C + A + P كلهم في نفس الوقت؟

وفقًا لـ CAP Theorem، أثناء Network Partition لازم تختار بين:

- Consistency
    
- Availability
    

لأن Partition Tolerance لازم تكون موجودة في Distributed System المفروض يستمر رغم انقطاع الشبكة.

خلينا نشوف الاختيارين.

### **CP — Consistency + Partition Tolerance**

النظام يفضل محافظ على Consistency حتى لو اضطر يرفض بعض Requests أو يخليها تنتظر.

مثال:

عندنا Bank Account رصيده 1000 EGP.

Node 1 وNode 2 مش قادرين يتواصلوا.

Node 2 عارفة إن الرصيد بقى 800، لكن Node 1 عندها القيمة القديمة 1000.

لو Node 1 سمحت بعملية Withdrawal اعتمادًا على البيانات القديمة، ممكن يحصل مشكلة في الحساب.

فالنظام يقرر يرفض أو يؤجل العملية لحد ما يقدر يضمن صحة البيانات 
![[Pasted image 20261220162618.png]]


**النتيجة:**

- Consistency: Preserved.
    
- Availability: May be sacrificed during partition.
    
- Partition Tolerance: Supported.
    

### **AP — Availability + Partition Tolerance**

هنا النظام بيقرر إنه يفضل يستقبل Requests حتى لو مش قادر يضمن إن كل الـ Nodes عندها أحدث Data.

مثال:

عندك Social Media Application.

المستخدم عمل Like على Post.

لو حصل Network Partition، النظام ممكن يسمح للـ Node المتاحة إنها تسجل الـ Like محليًا، وبعد رجوع الاتصال يحصل Synchronization بين الـ Nodes.

ممكن مؤقتًا تشوف اختلاف في عدد الـ Likes بين Nodes.

![[Pasted image 20261220162647.png]]
**النتيجة:**

- Availability: Preserved.
    
- Partition Tolerance: Supported.
    
- Strong Consistency: May be sacrificed temporarily.
    

### **مقارنة CP vs AP**

| Feature             | CP                    | AP             |
| ------------------- | --------------------- | -------------- |
| Consistency         | Preserved             | May be delayed |
| Availability        | May be sacrificed     | Preserved      |
| Partition Tolerance | Yes                   | Yes            |
| Behavior            | Reject/Delay requests | Serve requests |

**معلومة مهمة للانترفيو**

مش معنى إن CP System مش Available إنه النظام كله وقع.

ممكن بعض الـ Nodes تفضل شغالة وترد على Requests، لكن Requests معينة تتمنع لأنها مش قادرة تحقق الـ Consistency المطلوبة.

## **4. CAP Theorem — Important Interview Trap**

فيه سؤال بيتكرر:

**Why can't we have CA in a distributed system?**

الإجابة محتاجة نفهم نقطة مهمة.

لو مفيش Network Partition، ممكن تحقق Consistency وAvailability مع بعض.

لكن لما يحصل Network Partition، لازم تختار بين Consistency وAvailability.

عشان كده:

- CA: ممكن في غياب Network Partition.
    
- CP: Consistency + Partition Tolerance.
    
- AP: Availability + Partition Tolerance.
    

متقولش إن CA مستحيلة بشكل مطلق؛ الصياغة الصحيحة إنها لا تستطيع ضمان C وA معًا أثناء Partition مع تحمل هذا الـ Partition.

# **5. PACELC Theorem**

بعد CAP ظهر مفهوم تاني اسمه **PACELC**.

ليه؟

لأن CAP بيركز على المشكلة وقت حدوث Network Partition.

لكن في الحقيقة، حتى لما الشبكة تكون شغالة طبيعي، فيه Trade-off مهم بين:

- Latency
    
- Consistency
    

PACELC بيضيف النقطة دي.

معناه:

- **P:** If Partition occurs.
    
- **A:** Choose Availability.
    
- **C:** Choose Consistency.
    
- **E:** Else (if no partition).
    
- **L:** Choose lower Latency.
    
- **C:** Choose Consistency.
    

يعني:

> If there is a Partition, choose between Availability and Consistency; Else, choose between Latency and Consistency.

### **نفهم بمثال**

تخيل إن عندك Distributed Database فيها Replicas في أماكن مختلفة.

لما تعمل Write، محتاج تعرف هل هتستنى لحد ما الـ Replicas تؤكد إن البيانات وصلت ليها، ولا هترجع Response بسرعة؟

**Option 1: Prioritize Consistency**

تستنى تأكيد الـ Replicas المطلوبة.

- Data Consistency أقوى.
    
- Response ممكن يتأخر.
    

**Option 2: Prioritize Latency**

ترجع Response بسرعة بعد تأكيد عدد أقل من الـ Replicas.

- Response أسرع.
    
- ممكن بعض الـ Replicas لسه معندهاش أحدث Data.
    

### **PACELC Diagram**

![[Pasted image 20261220162737.png]]
### **CAP vs PACELC**

|CAP|PACELC|
|---|---|
|Focuses on Network Partition|Covers Partition and Normal Operation|
|C vs A during Partition|A vs C during Partition|
|Doesn't explicitly address normal-operation latency trade-off|L vs C when no partition|

**Interview Tip:** متحتاجش تدخل في تفاصيل معقدة عن PACELC. افهم الفكرة الأساسية والفرق عن CAP كويس.

# **6. BASE vs ACID**

دلوقتي وصلنا للجزء التاني من الموضوع.

إحنا عرفنا إن Distributed Systems ممكن تضحي بالـ Strong Consistency مؤقتًا لصالح Availability.

وده بياخدنا لمفهومين مهمين جدًا في Database Systems:

- ACID
    
- BASE
    

## **أولًا: ACID**

ACID عبارة عن أربع خصائص بتضمن إن الـ Database Transactions تتم بشكل موثوق.

# **A**

**Atomicity**

الـ Transaction تتم بالكامل أو لا تتم نهائيًا.

مثال: تحويل 500 جنيه من Account A إلى Account B.

لازم:

- يتم خصم 500 من A.
    
- يتم إضافة 500 إلى B.
    

مينفعش يتم الخصم من A والإضافة إلى B تفشل وتفضل العملية ناقصة.

# **C**

**Consistency**

الـ Transaction لازم تنقل الـ Database من Valid State إلى Valid State.

مثال: لو عندك Constraint بيمنع إن الرصيد يكون بالسالب، مينفعش Transaction تكسر القاعدة دي.

# **I**

**Isolation**

الـ Concurrent Transactions مينفعش تتداخل بطريقة تؤدي لنتائج غير صحيحة.

مثال: مستخدمين بيحاولوا يسحبوا فلوس من نفس الحساب في نفس الوقت.

الـ Database لازم تتحكم في الـ Concurrent Operations عشان تتجنب المشاكل.

# **D**

**Durability**

بمجرد ما الـ Transaction تعمل Commit بنجاح، البيانات تفضل محفوظة حتى لو حصل Crash بعد كده، وفقًا لضمانات التخزين والـ Database.

### **ACID Example in SQL**

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 500
WHERE id = 1;

UPDATE accounts
SET balance = balance + 500
WHERE id = 2;

COMMIT;
```

لو حصل Error قبل الـ Commit، نقدر نعمل:

```
ROLLBACK;
```

كده نضمن إن التحويل مش هيتم بشكل جزئي.

## **ثانيًا: BASE**

BASE هو نموذج بيظهر في تصميم بعض Distributed Systems، وبيكون أكثر مرونة في التعامل مع الـ Consistency.

BASE اختصار لـ:

- Basically Available
    
- Soft State
    
- Eventual Consistency
    

### **B — Basically Available**

معناها إن النظام بيحاول يفضل Available ويستقبل Requests حتى لو بعض أجزاء النظام فيها مشاكل.

مثال:

في E-commerce Application، لو حصلت مشكلة في بعض الـ Replicas، ممكن النظام يفضل يعرض المنتجات ويستقبل Requests من الـ Nodes المتاحة.

### **S — Soft State**

معناها إن حالة البيانات ممكن تتغير بمرور الوقت حتى من غير User Interaction مباشرة، بسبب عمليات Synchronization أو Replication.

مثال:

عندك Product موجود على 3 Nodes.

```
Node 1: Stock = 10
Node 2: Stock = 8
Node 3: Stock = 8
```

بسبب إن الـ Replication لسه مخلصتش، فيه اختلاف مؤقت في البيانات.

مع استمرار Synchronization، القيم هتتقارب.

### **E — Eventual Consistency**

دي أهم واحدة في BASE.

معناها إن لو مفيش Updates جديدة، ومع استمرار الاتصال بين الـ Nodes ونجاح عمليات Replication، فالـ Replicas هتوصل في النهاية لنفس القيمة.

مثال:

```
Initially:

Node 1 = 10
Node 2 = 8
Node 3 = 8

After Synchronization:

Node 1 = 8
Node 2 = 8
Node 3 = 8
```

Eventual Consistency

الـ Data مش لازم تكون متطابقة في كل لحظة، لكن المفروض تتطابق في النهاية تحت الظروف المناسبة.

## **7. ACID vs BASE**

|Comparison|ACID|BASE|
|---|---|---|
|Focus|Transaction Reliability|Availability & Scalability|
|Consistency|Strong transaction guarantees|Eventual consistency may be used|
|Availability|Depends on system design|Prioritized in BASE-style designs|
|Data State|More strictly controlled|Can be temporarily changing|
|Typical Use|Banking, Financial Transactions|Distributed Systems, Social Media|

**مهم:** مش معنى BASE إن النظام مفيهوش Consistency، لكن بيقبل إن الـ Consistency ممكن تكون Eventual بدل ما تكون فورية.

ومش معنى ACID إن الـ Database مش ممكن تكون Distributed أو Highly Available.

ACID وBASE مش عكس بعض بشكل مطلق، ومش شرط كل Database تكون واحدة منهم فقط.

# **8. PostgreSQL vs Cassandra**

دلوقتي نربط كل الكلام بالـ Databases.

![[Pasted image 20261220162808.png]]

**PostgreSQL**

Relational Database

SQL · ACID Transactions

[Welcome to The Apache Software Foundation | Apache Software Foundation](https://images.openai.com/static-rsc-4/RXnYk-8Xy2GxdHSTXyUxn4K1lUKId7z-NtACGnDMD2R9Eq3NyA2VwQuArfVAyw0HmJgQcUnuyG54GlkvGYFP6JDz6-MJtxlrrrKSxmRGIDYsTpvQAxH0-ZrueGp68dhU_ooNmmNaeX6JJXH45zJrP-QEz3417EbDOsDc7Q9CQPQ?purpose=inline)

**Apache Cassandra**

Distributed NoSQL

Wide-column · Distributed

### **PostgreSQL**

PostgreSQL هي Relational Database بتدعم:

- ACID Transactions.
    
- Strong Consistency داخل الـ Transaction وفقًا للـ Isolation Level.
    
- SQL.
    
- Foreign Keys.
    
- Constraints.
    

مثال:

لو عندك Banking System، وعايز تنفذ Money Transfer، PostgreSQL اختيار مناسب جدًا بسبب الـ Transaction Guarantees.

### **Cassandra**

Apache Cassandra هي Distributed NoSQL Database، مصممة للتعامل مع كميات ضخمة من البيانات وتوزيعها على Nodes متعددة.

من مميزاتها:

- High Availability.
    
- Horizontal Scalability.
    
- Replication.
    
- Fault Tolerance.
    
- Tunable Consistency.
    

Cassandra غالبًا بتُشرح كمثال على AP-oriented System في إعدادات معينة.

لكن خلي بالك: Cassandra بتدعم مستويات مختلفة من Consistency، فمش معنى إنها AP إنك ممنوع تحقق Stronger Consistency.

### **مقارنة عملية**

|Feature|PostgreSQL|Cassandra|
|---|---|---|
|Database Type|Relational|Wide-column NoSQL|
|Data Model|Tables & Relations|Partitioned Rows|
|Transactions|ACID|Limited transactional guarantees|
|Scaling|Traditionally vertical + read replicas; distributed options exist|Horizontal|
|Replication|Streaming Replication|Multi-node Replication|
|Consistency|Strong transactional guarantees|Tunable Consistency|
|Typical Choice|Financial & relational workloads|Large distributed workloads|

**تصحيح مهم للانترفيو:** متقولش إن PostgreSQL دايمًا CP وإن Cassandra دايمًا AP في كل إعداد. تصنيف CAP بيعتمد على الـ Deployment والـ Replication والـ Consistency Level وسلوك النظام وقت الـ Partition.

# **9. أسئلة Interview مهمة**

دي الأسئلة اللي عايزك تكون قادر تجاوب عليها من غير حفظ أعمى.

## **Basic Level**

**Q1. What is CAP Theorem?**

CAP Theorem states that during a network partition, a distributed data system must choose between Consistency and Availability.

**Q2. What is Consistency in CAP?**

It means that every read receives the most recent successfully written value, according to the system's consistency guarantee.

**Q3. What is Availability?**

Every request received by a non-failing node must receive a response, even if that response may not contain the latest data.

**Q4. What is Partition Tolerance?**

The system continues operating despite network communication failures between nodes.

**Q5. What is the difference between CP and AP?**

CP prioritizes consistency and may reject or delay requests during a partition, while AP prioritizes availability and may return temporarily stale data.

## **Intermediate Level**

**Q6. Why can't we achieve CA in a distributed system?**

CA can be achieved when there is no network partition. However, when a partition occurs, the system must choose between consistency and availability.

**Q7. What is PACELC?**

PACELC extends CAP by considering the trade-off between latency and consistency during normal operation, in addition to availability versus consistency during a partition.

**Q8. What is Eventual Consistency?**

It means that if no new updates occur and replication eventually succeeds, all replicas will converge to the same value.

**Q9. What is the difference between ACID and BASE?**

ACID focuses on reliable transactions and their guarantees, while BASE describes a design approach that prioritizes availability and allows temporary inconsistency.

**Q10. Is Cassandra always eventually consistent?**

No. Cassandra supports tunable consistency levels. Depending on the consistency level and replication configuration, stronger consistency guarantees can be achieved.

## **Scenario-Based Questions**

**Q11. You are building a banking application. Would you prioritize CP or AP? Why?**

I would prioritize consistency for critical financial operations because incorrect or stale balances could cause financial problems. I would rather reject or delay an operation than process it using unreliable data.

**Q12. You are building a social media application. Would AP be a reasonable choice?**

Yes. For features like likes and views, temporary inconsistencies can be acceptable, as long as the data eventually becomes consistent.

**Q13. If a network partition occurs, should an AP system stop accepting requests?**

Not necessarily. An AP-oriented system tries to continue serving requests through available nodes, even if some data is temporarily stale.

**Q14. Is ACID the opposite of CAP?**

No. They describe different concepts. ACID defines transaction properties, while CAP describes trade-offs in distributed systems during network partitions.

**Q15. Can PostgreSQL be used in a distributed architecture?**

Yes. PostgreSQL supports replication and can be used in distributed architectures. Its CAP behavior depends on the architecture and failure-handling strategy.

# **10. أهم نقاط الحفظ قبل الانترفيو**

**CAP**

- C = Consistency
    
- A = Availability
    
- P = Partition Tolerance
    
- During Partition: choose C or A.
    

**PACELC**

- Partition: A vs C.
    
- Else: Latency vs Consistency.
    

**ACID**

- Atomicity
    
- Consistency
    
- Isolation
    
- Durability
    

**BASE**

- Basically Available
    
- Soft State
    
- Eventual Consistency
    

**Database Examples**

- PostgreSQL: Relational, ACID transactions.
    
- Cassandra: Distributed NoSQL, Tunable Consistency.
    

# **11. اختبر فهمك — Interview Simulation**

عايزين نتأكد إنك فهمت مش حفظت.

هسألك سؤال واحد كل مرة، وإنت تجاوب كأنك في Interview، وأنا هقيّم إجابتك من 10، وأقولك إيه الصح وإيه اللي ناقص، وأديك إجابة نموذجية.

**Interview Practice**

Basic

Question 1 of 8

13%

## **What is CAP Theorem, and why can't we achieve all three properties during a network partition?**

Submit Answer

PreviousNext Question

**اتفاقنا في المواضيع الجاية:** هنحافظ على نفس مستوى الشرح: Fundamentals → How it works → Real-world examples → Comparisons → Interview questions → Scenario-based questions.

مش هندخل في تعقيدات Senior System Design إلا لو كانت نقطة أساسية فعلًا في فهم الموضوع أو سؤال شائع في المقابلات.