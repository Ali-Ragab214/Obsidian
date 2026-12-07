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

---
---
----
وأنا شغال على آخر مشروع ليا، قابلتني مشاكل الـ Concurrent Updates.

الأولى: إزاي أضمن إن Requestين بيعدلوا على نفس الـ Process ميضيعوش تعديلات بعض؟

والمشكلة التانية: إزاي أضمن إن بيانات معينة متتغيرش أثناء تنفيذ عملية حساسة زي إنشاء Purchase Order؟

وهنا تطرقت لمفهومين مهمين:

**Optimistic Locking & Pessimistic Locking.**

خلينا نفهم المشكلة الأولى..

تخيل إن عندك Product في المخزن، والـ Quantity بتاعته 10.

في نفس اللحظة، وصل Requestين بيحاولوا يعدلوا على نفس الـ Stock Balance.

الاتنين قرأوا إن الكمية 10، الأول خصم 3، والتاني خصم 4.

المفروض النتيجة النهائية تكون 3، لكن ممكن يحصل إن آخر Update يكتب فوق التعديل الأول، ووقتها نخسر جزء من التعديلات!

هنا استخدمت **Optimistic Locking** عن طريق `@Version`.

الفكرة ببساطة إن Hibernate بيضيف Version Check مع كل Update.
 
 فالكويري عندنا هتكون كدا 
 UPDATE  products 
 set quantity = 7,
    version = 1  
 WHERE id = 1
  AND version = 0;

فلما ال request التاني يجي يعدل بردوا  ويعمل update لل version from 0 to 1  واوريدي في حد عمل  update فهيطلعله OptimisticLockException

فلو Request عدّل البيانات وغيّر الـ Version، والـ Request التاني حاول يعدّل باستخدام Version قديمة، الـ Update بتاعه هيفشل، ونعرف إن البيانات اتغيرت بالفعل.

**طيب المشكلة التانية؟**

في بعض العمليات الحساسة، مش عايزين نستنى لحد ما يحصل Conflict ونكتشفه، لكن عايزين نمنع أي Transaction تانية من تعديل نفس الـ Row أثناء تنفيذ عمليتنا.

هنا استخدمت **Pessimistic Locking** عن طريق `PESSIMISTIC_WRITE`.

وده بيخلي الـ Database تعمل Row-Level Lock على البيانات اللي بنتعامل معاها.

يعني لو Transaction مسكت Lock على Row معينة، أي Transaction تانية بتحاول تعمل Lock متعارض على نفس الـ Row هتستنى لحد ما الأولى تخلص وتعمل Commit أو Rollback.

وبكده قدرنا نتحكم في الـ Concurrent Updates ونحافظ على  (Data Integrity).




----
final version 

 من أخطر Bugs الـ Backend : اللي بتعدّي من كل الـ Tests، وتظهر في الـ Production بس 
 
تخيل إن عندك Product في المخزن، والـ Available Quantity بتاعته 10، وفي نفس اللحظة وصل Requestين بيحاولوا يعملوا Update على نفس الـ Stock Balance!

إزاي تضمن إن كل عملية تحتفظ بتعديلاتها من غير ما يحصل تعارض أو Update يكتب فوق نتيجة Update تاني؟

وإزاي تمنع أي Transaction تانية إنها تعدّل على نفس البيانات أثناء تنفيذ عملية مهمة زي إنشاء Purchase Order؟

دي كانت من التحديات اللي قابلتني أثناء شغلي على آخر مشروع ليا، وخلتني أستخدم مفهومين مهمين جدًا في التعامل مع الـ Concurrent Transactions:

**Optimistic Locking & Pessimistic Locking.**

خلينا نفهم المشكلة الأولى..

الاتنين قرأوا إن الكمية 10، الأول خصم 3، والتاني خصم 4.

المفروض الكمية النهائية تكون 3، لكن ممكن يحصل إن آخر Update يكتب فوق نتيجة الـ Update الأول، ووقتها نخسر جزء من التعديلات!

هنا استخدمت **Optimistic Locking** عن طريق `@Version`.

الفكرة ببساطة إن Hibernate بيضيف Version Check مع كل Update، عشان يتأكد إن البيانات متغيرتش من وقت ما قرأناها.

يعني الـ SQL Query هتكون بالشكل ده:

```
UPDATE stock_balance
SET quantity = 7,
    version = 1
WHERE id = 1
AND version = 0;
```

أول Request لما يعمل Update، الـ Version بتتغير من 0 لـ 1.

لما الـ Request التاني ييجي يعمل Update باستخدام الـ Version القديمة (0)، مش هيلاقي أي Row مطابقة للشرط في الـ WHERE.

وبالتالي الـ Update هيفشل، وHibernate هيكتشف التعارض ويرمي `OptimisticLockException` أو استثناء متعلق بالـ Optimistic Locking.

وبكده منعنا مشكلة الـ Lost Updates.

**طيب المشكلة التانية؟**

في بعض العمليات الحساسة، مش عايزين نستنى لحد ما يحصل Conflict ونكتشفه، لكن عايزين نمنع الـ Transactions التانية من تعديل نفس الـ Row أثناء تنفيذ عمليتنا.

هنا استخدمت **Pessimistic Locking** عن طريق `PESSIMISTIC_WRITE`.

وده بيخلي الـ Database تعمل Row-Level Lock على البيانات اللي بنتعامل معاها.

يعني أول Transaction لما تمسك Lock على Row معينة، أي Transaction تانية تحاول تعمل Lock متعارض على نفس الـ Row هتضطر تستنى لحد ما الأولى تخلص وتعمل Commit أو Rollback.

وبكده قدرنا نتحكم في الـ Concurrent Updates ونحافظ على سلامة واتساق البيانات (Data Integrity & Consistency).

وفي النهاية، اختيار نوع الـ Locking بيعتمد على طبيعة الـ Business Scenario ومعدل حدوث الـ Concurrent Updates.