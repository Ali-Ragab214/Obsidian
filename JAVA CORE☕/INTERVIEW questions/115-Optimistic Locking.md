أنت فاهم الفكرة صح بنسبة كبيرة جدًا، بس فيه تفصيلة مهمة محتاجين نصححها.

`@Version` **مش معناها إننا بنعمل Lock على الـ Column اللي اسمها version، لكنها بتفعّل آلية اسمها Optimistic Locking على مستوى الـ Entity بالكامل.**

خلينا نمشي بمثال عملي.

## **1. إيه اللي بيحصل من غير Optimistic Locking؟**

افترض عندنا `ApprovalRequest`:

|id|status|version|
|---|---|---|
|10|PENDING|0|

 2 مديرين فتحوا نفس الطلب في نفس الوقت.

**Timeline**

1. **Manager A**
    
    قرأ الطلب: `status = PENDING`, `version = 0`
    
2. **Manager B**
    
    قرأ نفس الطلب: `status = PENDING`, `version = 0`
    
3. **Manager A**
    
    وافق على الطلب وغيّر Status إلى `APPROVED`.
    
4. **Manager B**
    
    حاول يرفض الطلب بناءً على البيانات القديمة.
    

من غير Optimistic Locking ممكن آخر Update يكتب فوق الأول، وده اسمه **Lost Update Problem**.

## **2. لما نستخدم @Version بيحصل إيه؟**

```
@Version
@Column(name = "version", nullable = false)
private Long version;
```

Hibernate بيتولى إدارة الـ Version تلقائيًا.

لما المدير A يقرأ الـ Entity:

```
status = PENDING
version = 0
```

والمدير B يقرأها برضه:

```
status = PENDING
version = 0
```

المدير A يعمل Update.

Hibernate تقريبًا بينفذ SQL بالشكل ده:

```
UPDATE approval_requests
SET status = 'APPROVED',
    version = 1
WHERE id = 10
  AND version = 0;
```

لاحظ الشرط:

```
AND version = 0
```

معناه: عدّل الـ Record بس لو لسه بنفس الـ Version اللي أنا قرأته.

الـ Update نجح، والـ Version بقت `1`.

## **3. طب المدير B هيحصل له إيه؟**

المدير B لسه معاه النسخة القديمة:

```
status = PENDING
version = 0
```

لما يحاول يعمل Update، Hibernate هيبعت تقريبًا:

```
UPDATE approval_requests
SET status = 'REJECTED',
    version = 1
WHERE id = 10
  AND version = 0;
```

لكن الـ Database عندها بالفعل:

```
version = 1
```

فالـ SQL هيعمل Update لـ:

0 Rows Updated

Hibernate يكتشف إن مفيش Rows اتعدّلت بسبب الـ Version Conflict، ويرمي Exception من نوع:

```
OptimisticLockException
```

ومع Spring ممكن تظهر في طبقة الـ Service كـ:

```
ObjectOptimisticLockingFailureException
```

وبالتالي المعاملة التانية بتفشل بدل ما تكتب فوق تعديل الأولى.

## **4. هل لازم الريكوستين يكونوا بيعدلوا الـ Version نفسها؟**

لأ!

دي أهم نقطة في سؤالك.

إنت مش محتاج تعمل Update يدوي للـ `version`، ولا محتاج تعمل Lock على الـ Column دي.

Hibernate هو اللي:

1. بيقرأ قيمة الـ Version.
    
2. بيضيفها لشرط الـ UPDATE.
    
3. بيزودها تلقائيًا بعد نجاح التعديل.
    
4. بيكتشف لو حد عدّل الـ Entity قبلك.
    

والـ Lock هنا بيحمي الـ Entity من الـ Concurrent Updates المتعارضة، مش مجرد الـ `version` field.

## **5. إمتى نستخدم Optimistic Locking؟**

concurrent requests possibility 

نستخدمه لما:

- الـ Concurrent Updates ممكن تحصل.
    
- التعارض مش متكرر بشكل كبير.
    
- مش عايزين نحجز Database Locks أثناء قراءة البيانات.
    
- مهم جدًا منع الكتابة فوق تعديلات مستخدم آخر.
    

في StockSavvy مثلًا:

- `ApprovalRequest`: مديرين ممكن يراجعوا نفس الطلب.
    
- `PurchaseOrder`: أكثر من User ممكن يعدّل نفس أمر الشراء.
    
- `StockBalance`: هنا عندك استخدام مختلف؛ أنت مستخدم `PESSIMISTIC_WRITE` لأن تحديث الرصيد محتاج حماية مباشرة أثناء العمليات المتزامنة.
    

**الفرق المهم:**

| Optimistic Locking       | Pessimistic Locking                      |
| ------------------------ | ---------------------------------------- |
| يفترض إن التعارض قليل    | يتوقع احتمال التعارض                     |
| لا يحجز Lock عند القراءة | يحجز Lock على البيانات                   |
| يكتشف التعارض عند Update | يمنع التعديل المتزامن حتى يتحرر الـ Lock |
| `@Version`               | `@Lock(PESSIMISTIC_WRITE)`               |
|                          |                                          |

## **سؤال أتأكد بيه إنك فهمت**

لو عندنا Entity عليها `@Version`، وManager A وManager B قرأوا نفس الـ Entity والـ Version كانت `5`.

Manager A عمل Update ونجح.

**إيه قيمة الـ Version في Database دلوقتي؟ وإيه اللي هيحصل لو Manager B حاول يعمل Update باستخدام الـ Entity القديمة اللي عنده؟**