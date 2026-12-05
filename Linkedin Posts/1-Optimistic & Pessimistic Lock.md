طبعًا! ودي من أقوى المشاكل اللي ممكن تحكي عنها في انترفيو Java Backend، خصوصًا إنك مش بتتكلم عن مشكلة نظرية قرأتها، أنت قابلتك أثناء تطوير StockSavvy وطبّقت حلين مختلفين حسب طبيعة الـ Use Case.

بس الأهم إنك تحكيها باعتبارها **Concurrency Problem** مش مجرد إنك استخدمت Annotation.

## **إزاي تحكي المشكلة في الانترفيو؟**

ممكن تقول:

**1. The Problem**

> While developing StockSavvy, I faced concurrency issues when multiple users attempted to modify the same data simultaneously.
> 
> For example, multiple managers could review and update the same ApprovalRequest, or multiple operations could attempt to modify the same stock balance.

**2. The Challenge**

> I needed to prevent race conditions and lost updates while maintaining data consistency, especially in critical inventory operations.

**3. The Solution**

استخدمت استراتيجيتين مختلفتين:

- **Optimistic Locking:** استخدمت `@Version` في `ApprovalRequest` و`PurchaseOrder` لمنع Lost Updates. لو اتنين عدّلوا نفس الـ Entity بنفس الـ Version، أول Update ينجح والتاني يفشل بـ Optimistic Lock Exception.
    
- **Pessimistic Locking:** استخدمت `PESSIMISTIC_WRITE` في `StockBalance` عشان أقفل الـ Row أثناء الـ Transaction، وبالتالي العمليات المتزامنة اللي بتحاول تعدّل نفس الرصيد تستنى لحد ما الـ Lock يتحرر.
    

**4. The Result**

> This helped me protect data consistency and choose the appropriate concurrency control strategy based on the business operation and expected contention.

## **إيه اللي يخلي إجابتك قوية فعلًا؟**

لو الـ Interviewer سألك:

|السؤال|النقطة اللي توضحها|
|---|---|
|Why not use Optimistic everywhere?|احتمالية الـ contention وأثر تكرار الـ retries|
|Why not use Pessimistic everywhere?|Blocking، Lock contention، واحتمالية Deadlocks|
|What happens if two users update the same entity?|Version check وOptimisticLockException|
|What happens if a transaction fails while holding a lock?|الـ Database بتعمل rollback وتحرر الـ locks عند انتهاء الـ transaction|

## **تقييمي**

Strong interview example

دي مشكلة ممتازة تحكيها لأنها بتثبت إنك فاهم:

- Database concurrency.
    
- JPA/Hibernate.
    
- Transactions.
    
- Race Conditions.
    
- Data Consistency.
    
- Trade-offs في Software Design.
    

**ونصيحتي:** متقولش إنك استخدمت الاتنين وخلاص. وضّح ليه اخترت Optimistic في مكان وPessimistic في مكان تاني. دي بالذات النقطة اللي هتفرق بين حد حافظ المصطلحات ومهندس فاهم الـ trade-offs.

ممكن كمان نتدرب على إجابة السؤال ده كأننا في Interview حقيقي، وأنا أقيّم إجابتك من 10.