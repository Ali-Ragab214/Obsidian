
خلينا ننسى التعريفات مؤقتًا ونبدأ من الصفر، بمثال عملي واحد نمشي فيه خطوة خطوة، وبعدها نربطه بالـ Replication والـ Sharding والـ Indexing.

# **1. الأول: إحنا عندنا مشكلة إيه؟**

تخيل إن عندك E-commerce application، وعندك جدول اسمه `orders`:

**orders table**

|id|customer_id|amount|created_at|
|---|---|---|---|
|1|10|500|2024-03-10|
|2|20|300|2025-06-15|
|3|10|700|2026-01-20|
|4|30|200|2024-08-12|
|5|40|900|2026-05-03|

تخيل إن الجدول ده مش فيه 5 Rows، لكن فيه **100 Million Rows**.

كل الـ Rows دي موجودة في نفس الـ Table.

ومع الوقت، بقى عندك احتياج تنظّم البيانات دي، وتسهّل الوصول لجزء معين منها، وتسهّل إدارة البيانات القديمة.

هنا بيظهر مفهوم اسمه **Partitioning**.

# **2. يعني إيه Partitioning فعلًا؟**

ببساطة، بدل ما نخلي الـ 100 Million Rows كلهم في جزء واحد، بنقسمهم إلى أجزاء أصغر اسمها **Partitions**.

خلينا نقسم جدول `orders` حسب سنة إنشاء الـ Order:

**قبل الـ Partitioning**

**orders**

# **100 Million Rows**

كل البيانات في جدول واحد

**بعد الـ Partitioning**

**orders****_****2024**

# **30M**

Orders created in 2024

**orders****_****2025**

# **35M**

Orders created in 2025

**orders****_****2026**

# **35M**

Orders created in 2026

الأرقام للتوضيح فقط. كل Partition فيها Rows مختلفة من الجدول الأصلي.

خد بالك من أهم نقطة:

**إحنا مش بنعمل Copy للبيانات!**

يعني مش كل Partition فيها الـ 100 مليون Row.

لأ، إحنا بنوزّع الـ Rows نفسها على أجزاء مختلفة:

- `orders_2024` فيها Orders سنة 2024.
    
- `orders_2025` فيها Orders سنة 2025.
    
- `orders_2026` فيها Orders سنة 2026.
    

كل Row موجودة في الـ Partition المناسبة ليها، مش نسخة منها في كل Partition.

وده اسمه **Horizontal Partitioning**؛ لأننا قسمنا الـ Rows، لكن الأعمدة فضلت زي ما هي.

# **3. طيب مين بيقسم الـ Table؟ وإحنا بنعمل ده إزاي؟**

دي أهم نقطة.

في PostgreSQL مثلًا، إحنا بنعمل Partitioning عن طريق SQL DDL Commands.

يعني بنقول للـ Database:

1. اعملي Parent Table.
    
2. خلي التقسيم بناءً على عمود معين.
    
3. حددي قواعد التقسيم.
    
4. اعملي Partitions لكل مجموعة بيانات.
    

خلينا نشوف ده عمليًا.

**الخطوة الأولى: إنشاء الـ Parent Table**

```sql
CREATE TABLE orders (
    id BIGINT,
    customer_id BIGINT,
    amount NUMERIC(10, 2),
    created_at DATE NOT NULL
)
PARTITION BY RANGE (created_at);
```

ركز في السطرين دول:

```sql
PARTITION BY RANGE (created_at)
```

معناهم:

- `PARTITION BY`: أنا عايز أقسم الجدول.
    
- `RANGE`: طريقة التقسيم هتكون باستخدام Ranges.
    
- `created_at`: العمود اللي هحدد بناءً عليه كل Row تروح فين.
    

الجدول `orders` هنا اسمه **Parent Table**، وهو الجدول اللي الـ Application هتتعامل معاه.

**الخطوة الثانية: إنشاء الـ Partitions**

```sql
CREATE TABLE orders_2025
PARTITION OF orders
FOR VALUES FROM ('2025-01-01')
TO ('2026-01-01');
```

كده عملنا Partition تستقبل Orders من بداية 2025 لحد قبل بداية 2026.

ونعمل واحدة تانية:

```sql
CREATE TABLE orders_2026
PARTITION OF orders
FOR VALUES FROM ('2026-01-01')
TO ('2027-01-01');
```

بقى عندنا:

- Parent Table: `orders`
    
- Child Partition: `orders_2025`
    
- Child Partition: `orders_2026`
    

**الخطوة الثالثة: نعمل Insert عادي جدًا**

```sql
INSERT INTO orders
(id, customer_id, amount, created_at)
VALUES
(1, 10, 500, '2025-06-15');
```

إحنا عملنا Insert في `orders`، مش `orders_2025`.

لكن PostgreSQL هتبص على قيمة `created_at` وتلاقي إن التاريخ ده يقع داخل Range بتاع `orders_2025`، فتحط الـ Row هناك تلقائيًا.

**كيف يتم توجيه الـ Row؟**

**INSERT INTO orders**

created_at = 2025-06-15

**PostgreSQL checks the Partition Key**

Which range contains 2025-06-15?

Selected Partition

**orders****_****2025**

The row is stored here

إذن: **إحنا اللي بنحدد قواعد التقسيم وننشئ الـ Partitions، والـ Database هي اللي بتوجّه كل Row للـ Partition المناسبة تلقائيًا.**

ومش لازم الـ Application تعرف أسماء الـ Partitions أصلًا.

# **4. طيب لما أعمل SELECT، هقرأ منين؟**

دي نقطة مهمة جدًا.

إنت مش محتاج تعمل Query على كل Partition بنفسك.

تقدر تعمل:

```
SELECT *
FROM orders
WHERE created_at >= '2025-01-01'
  AND created_at < '2026-01-01';
```

لاحظ إننا بنعمل Query على الـ Parent Table `orders`.

# في PostgreSQL، الـ Primary Key في Partitioned Table لازم يتضمن الـ Partition Key، اللي هو `age` هنا.
عشان كدا جدول اليوزرس اللي تحت هنحتاج نعدله


```sql

--wrong 
CREATE TABLE users 
(
id BIGINT PRIMARY KEY, 
name varchar(50),
age numeric,
address varchar(50)
);
PARTITION BY RANGE (age)


--right
CREATE TABLE users (
    id BIGINT,
    name VARCHAR(50),
    age NUMERIC,
    address VARCHAR(50),
    PRIMARY KEY (id, age)
)
PARTITION BY RANGE (age);


CREATE TABLE users_18_48
PARTITION OF users
FOR VALUES FROM(18)
TO(100)L


CREATE TABLE users_48_100
PARTITION OF users
FOR VALUES FROM(18)
TO(100)L

```

![[Pasted image 20261221175044.png]]


PostgreSQL تقدر تعرف إن الـ Query محتاجة بيانات سنة 2025، وبالتالي تستبعد الـ Partitions اللي مستحيل تحتوي على البيانات المطلوبة.

**Partition Pruning**

`WHERE created_at is in 2025`

**2024**

Skipped

**2025**

Scanned

**2026**

Skipped

وده اسمه **Partition Pruning**.

يعني الـ Database بتستبعد الـ Partitions اللي مش محتاجاها بدل ما تفحصها كلها.

لكن خلي بالك: ده مش معناه إن الـ Partition المختارة مفيهاش غير البيانات المطلوبة؛ ممكن لسه تحتاج تبحث جواها.

# **5. أنواع Partitioning بقى، بعد ما فهمنا الفكرة**

الأنواع دي مش طرق مختلفة لإنشاء قواعد بيانات؛ دي **طرق مختلفة لتحديد كل Row هتروح أنهي Partition**.

خلينا نستخدم نفس جدول `orders`.

## **A. Range Partitioning**

هنا بنقسم بناءً على نطاقات من القيم.

مثلاً `created_at`:

|Partition|الشرط|
|---|---|
|`orders_2024`|تاريخ في 2024|
|`orders_2025`|تاريخ في 2025|
|`orders_2026`|تاريخ في 2026|

مثال تاني ممكن نقسم بناءً على `amount`:

|Partition|Range|
|---|---|
|`orders_low`|Amount من 0 إلى أقل من 1000|
|`orders_medium`|من 1000 إلى أقل من 5000|
|`orders_high`|5000 أو أكثر|

إذن مش لازم يكون تاريخ؛ ممكن أي عمود قيمه ينفع تتقسم لنطاقات.

**إمتى أستخدمه؟**

لما الـ Queries بتاعتي بتعتمد كتير على Ranges، زي التاريخ أو السعر، أو لما أحتاج أحذف بيانات قديمة بسهولة.

## **B. List Partitioning**

هنا مش بنقسم بناءً على Range، لكن بنحدد قيم بعينها.

مثلاً عندي عمود `region`:

|Partition|القيم الموجودة|
|---|---|
|`orders_eg`|`EG`|
|`orders_us`|`US`|
|`orders_eu`|`EU`|

يعني لو عملت Insert لـ Order والـ `region = 'EG'`، تروح للـ Partition الخاصة بمصر.

مثال PostgreSQL:

```sql
CREATE TABLE orders (
    id BIGINT,
    region VARCHAR(10)
)
PARTITION BY LIST (region);
```

```sql
CREATE TABLE orders_eg
PARTITION OF orders
FOR VALUES IN ('EG');

CREATE TABLE orders_us
PARTITION OF orders
FOR VALUES IN ('US');
```

**إمتى أستخدمه؟**

لما البيانات عندي متقسمة حسب Categories واضحة، زي Regions أو Types أو Statuses، بشرط إن توزيع البيانات يكون مناسب.

## **C. Hash Partitioning**

وده مختلف شوية.

هنا الـ Database بتستخدم **Hash Function** على قيمة العمود عشان تحدد الـ Partition.

تخيل عندنا 4 Partitions، واخترنا `customer_id`:

```
hash(customer_id) % 4
```

بشكل مبسط، ناتج العملية بيحدد رقم الـ Partition.

مثلاً:

|customer_id|ناتج التوزيع|Partition|
|---|---|---|
|10|0|Partition 0|
|20|2|Partition 2|
|30|1|Partition 1|
|40|3|Partition 3|

أرقام توضيحية لتبسيط الفكرة، مش نواتج Hash حقيقية مضمونة.

الفكرة إننا بنوزّع الـ Rows باستخدام Hash بدل ما نقول تاريخ كذا يروح هنا أو Region كذا تروح هنا.

**إمتى أستخدمه؟**

لما أحتاج توزيع البيانات على Partitions متعددة بناءً على Key، ومش محتاج تقسيمها حسب تاريخ أو Category معينة.

في PostgreSQL ممكن نكتبه كده:

```
CREATE TABLE orders (
    id BIGINT,
    customer_id BIGINT
)
PARTITION BY HASH (customer_id);
```

وبعدين نحدد عدد الـ Partitions:

```
CREATE TABLE orders_0
PARTITION OF orders
FOR VALUES WITH (MODULUS 4, REMAINDER 0);

CREATE TABLE orders_1
PARTITION OF orders
FOR VALUES WITH (MODULUS 4, REMAINDER 1);
```

ونكمل بنفس الطريقة لـ `REMAINDER 2` و`REMAINDER 3`.

**احفظ الفرق ده:**

|النوع|الـ Database بتقرر بناءً على إيه؟|
|---|---|
|Range|القيمة تقع في أنهي Range؟|
|List|القيمة تساوي أنهي قيمة محددة؟|
|Hash|ناتج الـ Hash يوجّهها لأنهي Partition؟|

# **6. نربط Partitioning بـ Replication وSharding وIndexing**

خلينا نرجع لنفس المشكلة: عندك `orders` فيها 100 مليون Row.

كل Topic من دول بيحل مشكلة مختلفة:

**Partitioning**

تقسيم البيانات

بقسم الجدول لأجزاء أصغر، وكل جزء فيه مجموعة مختلفة من الـ Rows.

مثلاً: Orders 2024 في Partition، وOrders 2025 في Partition تانية.

**Sharding**

توزيع على Servers

بدل ما كل البيانات تبقى على Database Server واحدة، بوزع أجزاء مختلفة منها على Database Servers مختلفة.

مثلاً: بيانات Customers معينة على Server A، والباقي على Server B.

**Replication**

نسخ البيانات

بعمل Copies من نفس البيانات على Database Instances تانية.

مثلاً: Primary وReplica فيها نسخة من بيانات الـ Primary.

**Indexing**

تسريع البحث

بعمل Index يساعد الـ Database تلاقي الـ Rows المطلوبة بسرعة بدل البحث في بيانات كتير.

مثلاً: Index على customer_id.

## **طب هل ممكن نستخدمهم مع بعض؟**

آه، ودي أهم نقطة في System Design.

تخيل إن التطبيق كبر جدًا:

1. نستخدم **Sharding** لتوزيع بيانات العملاء على أكتر من Database Server.
    
2. داخل كل Shard، نستخدم **Partitioning** لتقسيم جدول `orders` حسب السنة.
    
3. نستخدم **Replication** لعمل Replicas لكل Shard.
    
4. نستخدم **Indexing** لتحسين البحث داخل البيانات.
    

يعني مش لازم تختار واحد وتسيب الباقي؛ ممكن كل تقنية تكمل التانية.

# **7. طيب هل Partitioning بيخلي الـ Database أسرع دائمًا؟**

لأ.

لو عندك Query بتطلب كل الـ Orders:

```
SELECT SUM(amount)
FROM orders;
```

هنا غالبًا محتاجين نقرأ من كل الـ Partitions عشان نحسب الإجمالي.

وكمان لو عملت Partitioning حسب `created_at`، لكن معظم Queries بتاعتك بتبحث بـ `customer_id` من غير تحديد تاريخ، ممكن الـ Database تضطر تبحث في أكتر من Partition.

عشان كده اختيار **Partition Key** مهم جدًا.

وده بيربطنا بالـ Indexing:

- Partitioning يقلل نطاق البيانات اللي محتاجين نفحصه لما الـ Query تسمح بـ Partition Pruning.
    
- Indexing يساعدنا نلاقي الـ Rows المطلوبة داخل البيانات.
    
- الاتنين ممكن يشتغلوا مع بعض، لكن واحد مش بديل للتاني.
    

# **8. هل الـ Partitions دي Tables حقيقية؟**

أيوه، في PostgreSQL كل Partition بتكون Table فعلية لها تخزينها الخاص، لكنها مرتبطة بالـ Parent Table.

يعني عندك:

```
Database
│
└── orders  (Parent Table)
    │
    ├── orders_2024 (Partition)
    ├── orders_2025 (Partition)
    └── orders_2026 (Partition)
```

لكن خد بالك: كل ده جوه نفس الـ Database، ومش معناه إن عندك 3 Database Servers.

وده الفرق الأساسي عن Sharding.

# **9. ملخص التوبيك كله في دماغك**

|السؤال|الإجابة|
|---|---|
|What is Partitioning?|تقسيم Rows الجدول إلى أجزاء أصغر.|
|Who creates partitions?|إحنا بنحدد القواعد وبننشىء الـ Partitions.|
|Who routes inserted rows?|الـ Database تلقائيًا.|
|What is Partition Key?|العمود اللي التقسيم بيعتمد عليه.|
|What is Partition Pruning?|استبعاد الـ Partitions غير المطلوبة في الـ Query.|
|Does it create copies?|لأ، كل Row بتتخزن في Partition واحدة.|
|Does it require multiple DB servers?|لأ، ممكن يكون داخل نفس الـ Database Server.|
|What are the main types?|Range, List, Hash.|

**وأهم حاجة عايزك تخرج بيها:**

Partitioning مش زي Replication؛ في Replication بنعمل نسخ من نفس البيانات على Instances تانية، لكن في Partitioning بنقسّم بيانات الجدول نفسه إلى أجزاء، والـ Database بتعرف كل Row مكانها بناءً على القاعدة اللي إحنا حددناها.

# **10. نتأكد إن الفكرة وصلت**

مش عايزك تحفظ الإجابة. جاوبني على السيناريو ده:

عندنا جدول `employees`:

|id|name|department|
|---|---|---|
|1|Ahmed|IT|
|2|Sara|HR|
|3|Ali|IT|
|4|Mona|Finance|

قررنا نعمل Partitioning باستخدام `department`، بحيث كل Department تكون في Partition منفصلة.

**السؤال 1:**

لو عملنا Insert لـ Employee جديد والـ `department = 'IT'`، إيه اللي يحصل؟

الـ Row تتخزن في كل الـ Partitions.

الـ Database توجّه الـ Row إلى Partition الـ IT.

لازم الـ Application تعمل Insert بنفسها في جدول الـ IT.

تحقق من إجابتي

عايزين نبني الفهم واحدة واحدة لحد ما تقدر تشرح التوبيك ده في Interview من غير ما تحفظ كلام.

