أيوه بالضبط. هنمشي مع Gemini Helium على **الـ 5 Phases اللي اقترحها هو في الـ Audit** بدل تقسيم الـ 8 Phases القديم.

وده مش معناه إننا حذفنا Tasks أو قللنا الـ Scope بتاع P4-T2؛ إحنا بس جمعنا الخطوات المرتبطة ببعض في مجموعات أكبر ومنطقية.

## **الـ 5 Phases اللي هنمشي عليها**

|Phase|هنعمل إيه؟|
|---|---|
|1. LLM Gateway & AI Config|تجهيز `LlmGateway` والـ implementations والـ AI configuration.|
|2. Repository Extensions & Retrieval|تجهيز الـ repository methods وتنفيذ `RetrievalService` والبحث باستخدام pgvector.|
|3. Prompt & Chat Service|بناء الـ prompt وتنفيذ الـ RAG chat logic والـ grounding والـ exact SQL price lookup.|
|4. API / DTO / Security|إنشاء الـ REST endpoints والـ DTOs وتطبيق الـ authorization.|
|5. Integration Tests & Final Verification|اختبارات الـ integration والـ multi-tenancy، ثم `./mvnw clean verify` والتوثيق والـ handoff.|

## **البرومبت اللي هتديهوله هيعمل إيه؟**

البرومبت عبارة عن **Approval + Implementation Instructions**، يعني أنت بتوافق له يبدأ التنفيذ، لكن بتحطله شروط وحدود واضحة.

بالتحديد:

1. **يبدأ التنفيذ على الـ 5 Phases** بالترتيب، مش ينفذ كل حاجة عشوائي.
    
2. يعيد استخدام الموجود من P4-T1، خصوصًا `VectorStoreRepository` و`ChunkEmbeddingGenerator` بدل ما يعمل implementation مكرر.
    
3. ما يعملش Migration جديدة أو يضيف Dependencies من غير ضرورة.
    
4. يعمل `RagQuery` audit record واحد لكل Chat Request، ويتجنب الـ duplicate audit records.
    
5. يتعامل مع الأسعار عن طريق SQL، مش يعتمد على Vector Search في استخراج أرقام الأسعار.
    
6. يحافظ على الـ Multi-Tenant Isolation، وما يسمحش لأي Tenant يشوف بيانات Tenant تاني.
    
7. يحافظ على الـ legacy roles الموجودة بدل ما يعمل RBAC refactor.
    
8. يحافظ على كل التعديلات الموجودة في الـ working tree، خصوصًا `AgentRunContext.java` وباقي الملفات المعدّلة.
    
9. يلتزم بالـ tests والـ final verification المطلوبين في المهمة.
    

## **هل نسيبه ينفذ الـ 5 Phases مرة واحدة؟**

**لا، الأفضل نمشي Phase by Phase.**

يعني:

1. **Phase 1**
    
    ينفذها ويقدم تقرير بالملفات والتغييرات والقرارات.
    
2. **نراجع النتيجة**
    
    نتأكد إنه التزم بالـ architecture ومفيش overengineering أو تغييرات خارج الـ scope.
    
3. **نوافق على Phase 2**
    
    ونكرر نفس العملية لحد Phase 5.
    

**ليه؟** لأن لو سِبناه ينفذ الخمس مراحل مرة واحدة، ممكن نكتشف في الآخر إن قرار معماري غلط في Phase 1 أثّر على كل اللي بعده، وساعتها التصحيح هيكون أصعب.

كمان فيه شرط مهم جدًا في الـ RAG: الـ SQL price lookup لوحده مش كفاية لتجاوز شرط الـ similarity threshold. لازم يكون فيه PO evidence مؤهل للاسترجاع، والسعر الدقيق يتربط بالمصدر ده، وإلا يرجع No Answer حسب الـ Task Spec.

**الخلاصة:** وافق على الـ 5 Phases، وخلّيه يبدأ Phase 1 فقط، وبعد ما يخلص ابعتلي تقريره ونراجعه قبل ما نسمحله يكمل.

ده أنسب Workflow للمهمة دي، خصوصًا إننا عايزين تنفيذ مضبوط بأقل تغييرات ممكنة.




acme
```json
c3b78ad1-4c5d-4574-93ff-a950133cbdf0
```



```json
79df8c66-451f-402e-8923-fbb0e0e37a82
```


po
```json
68457df7-5fdb-45dd-a3b6-54b2b65192ea
```