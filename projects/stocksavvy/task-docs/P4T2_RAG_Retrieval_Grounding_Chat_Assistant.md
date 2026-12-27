# P4-T2 --- RAG Retrieval, Grounding & Chat Assistant

> \[!info\] Task Information - Phase: 4 --- RAG Foundation - Effort:
> Medium (M) - Official estimate: 4--5 days - Checklist items: 84 -
> Status: Not Started - Depends on: P4-T1 (§6.9)

> \[!warning\] How to use this checklist - Check a subtask only after
> its implementation/review is actually complete. - T1 is read-only: do
> not modify project files during the audit. - Complete one task group
> at a time; review its deliverables before moving on. - Do not start
> P5-T1 as part of this task.

## Overall Progress

``` dataviewjs
const tasks = dv.current().file.tasks;
const total = tasks.length;
const done = tasks.where(t => t.completed).length;
const pct = total === 0 ? 0 : Math.round(done / total * 100);
dv.paragraph(`**${done} / ${total} subtasks completed — ${pct}%**`);
dv.el('progress', '', { attr: { max: Math.max(total, 1), value: done } });
```

## Task Group Progress

``` dataviewjs
const tasks = dv.current().file.tasks;
const groups = tasks.groupBy(t => t.section.subpath);
for (const g of groups) {
  const total = g.rows.length;
  const done = g.rows.where(t => t.completed).length;
  const pct = total === 0 ? 0 : Math.round(done / total * 100);
  dv.paragraph(`**${g.key}** — ${done}/${total} (${pct}%)`);
  dv.el('progress', '', { attr: { max: Math.max(total, 1), value: done } });
}
```

------------------------------------------------------------------------

## T1 --- Repository Audit & Architecture Design

> فهم الموجود قبل أي تعديل وتحديد خطة التنفيذ.

-   [ ] قراءة agent_rules و project_snapshot و HANDOFF_LOG وآخر SPEC.
-   [ ] التحقق من جميع Prerequisites داخل الكود الفعلي.
-   [ ] مراجعة P4-T1: knowledge_chunks و knowledge_documents و
    rag_queries.
-   [ ] مراجعة EmbeddingModel و Vector Repository و Tenant Context.
-   [ ] مراجعة purchase_order_lines و Vendor و Product relationships.
-   [ ] مراجعة Security و Roles و Existing AI Configuration.
-   [ ] تحديد الـ Classes الموجودة والناقصة والـ Migrations والـ Indexes
    المطلوبة.
-   [ ] إعداد Architecture Plan و Risks و Implementation Plan بدون تعديل
    ملفات.

### Definition of done for this group

-   [ ] All subtasks above are verified.
-   [ ] Relevant tests/evidence are reviewed.
-   [ ] Changes stay within P4-T2 scope.

## T2 --- Database Indexes & Retrieval Infrastructure

> تجهيز طبقة الوصول للداتا والـ Database Queries.

-   [ ] مراجعة Indexes الحالية في Tenant Migrations.
-   [ ] إضافة Composite Indexes الناقصة حسب الـ Planned Retrieval
    Queries.
-   [ ] تحديد Repository methods للـ Metadata Filtering.
-   [ ] تنفيذ Tenant-scoped queries للـ Knowledge Chunks.
-   [ ] دعم optional filters: vendorId و sku و sourceType.
-   [ ] دعم soft-delete و document status constraints حسب تصميم P4-T1.
-   [ ] تجهيز Query للـ Exact Purchase Price من purchase_order_lines.
-   [ ] اختبار SQL queries والـ Indexes وعدم تكرار الموجود.

### Definition of done for this group

-   [ ] All subtasks above are verified.
-   [ ] Relevant tests/evidence are reviewed.
-   [ ] Changes stay within P4-T2 scope.

## T3 --- Query Planning & Retrieval Service

> فهم السؤال واستخراج الفلاتر وتنفيذ Semantic Retrieval.

-   [ ] إنشاء RetrievalQuery و RetrievedChunk.
-   [ ] إنشاء QueryFilterExtractor.
-   [ ] استخراج SKU باستخدام Regex: `SKU-\d+`.
-   [ ] استخراج Vendor Name باستخدام case-insensitive lookup داخل
    Tenant.
-   [ ] استخراج Source Type hints.
-   [ ] دمج Explicit Request Filters مع Deterministic Filters مع
    validation.
-   [ ] تنفيذ Query Embedding باستخدام EmbeddingModel.
-   [ ] تنفيذ Vector Similarity Search باستخدام pgvector.
-   [ ] دعم topK default = 8 مع validation و maximum مناسب.
-   [ ] إرجاع Content و Metadata و Distance/Score و Document Title.
-   [ ] دعم filter-only mode بدون Embedding عند الحاجة.

### Definition of done for this group

-   [ ] All subtasks above are verified.
-   [ ] Relevant tests/evidence are reviewed.
-   [ ] Changes stay within P4-T2 scope.

## T4 --- Hybrid Retrieval & Exact SQL Grounding

> دمج المعلومات المسترجعة من Vector Search مع الأرقام الدقيقة من SQL.

-   [ ] تحديد Price History Intent بشكل Deterministic.
-   [ ] التأكد من استخراج Vendor و SKU والتحقق من انتمائهم للـ Tenant.
-   [ ] تنفيذ lastPurchasePrice(vendorId, sku).
-   [ ] التحقق من معنى Last Purchase حسب تاريخ الشراء وحالة الـ PO والـ
    Soft Delete.
-   [ ] استرجاع PO و Negotiation Transcript chunks المرتبطة بالسؤال.
-   [ ] تجهيز SQL facts منفصلة عن RAG context.
-   [ ] ربط Exact Price بالـ Prompt دون الاعتماد على Vector Similarity
    لتحديد السعر.
-   [ ] إضافة Tests تضمن عدم اختراع أو تغيير السعر.

### Definition of done for this group

-   [ ] All subtasks above are verified.
-   [ ] Relevant tests/evidence are reviewed.
-   [ ] Changes stay within P4-T2 scope.

## T5 --- LLM Gateway, Prompt Builder & Grounding

> إنشاء Abstraction للتعامل مع الـ LLM ومنع الـ Hallucination.

-   [ ] إنشاء LlmGateway interface: complete و completeJson.
-   [ ] تنفيذ SpringAiLlmGateway باستخدام Spring AI.
-   [ ] تنفيذ DeterministicLlmGateway للـ Demo والـ Tests.
-   [ ] تجهيز AiConfig و Conditional Beans حسب AI Properties.
-   [ ] إنشاء RagPromptBuilder.
-   [ ] إنشاء resources/prompts/rag-answer-v1.st.
-   [ ] إضافة Numbered Context و Citation Instructions.
-   [ ] إضافة Prompt Injection Defense واعتبار Documents Untrusted Data.
-   [ ] تحديد Context Length و Strip Control Characters.
-   [ ] ضبط Temperature \<= 0.2.
-   [ ] تنفيذ No-answer policy عند عدم وجود Chunks أو انخفاض Similarity
    عن Threshold.
-   [ ] التحقق من أن كل معلومة في الإجابة مدعومة بمصدر أو SQL fact.

### Definition of done for this group

-   [ ] All subtasks above are verified.
-   [ ] Relevant tests/evidence are reviewed.
-   [ ] Changes stay within P4-T2 scope.

## T6 --- RagChatService & REST APIs

> تجميع المكونات في Business Flow وتوفير Chat Endpoints.

-   [ ] إنشاء RagChatService و Implementation.
-   [ ] تنفيذ كامل Chat Flow من السؤال إلى Retrieval ثم Prompt ثم LLM.
-   [ ] إنشاء RagChatRequest و RagChatResponse.
-   [ ] إضافة Sources DTO بالحقول المطلوبة.
-   [ ] إرجاع grounded و sources و queryId.
-   [ ] إنشاء RagChatController.
-   [ ] تنفيذ POST /api/v1/ai/chat.
-   [ ] تنفيذ GET /api/v1/ai/chat/history?page=&size=.
-   [ ] تنفيذ GET /api/v1/ai/chat/{queryId}.
-   [ ] تطبيق Manager و Staff Security Rules.
-   [ ] ضمان أن Chat Endpoint Read-only ولا ينفذ أي Stock أو PO
    Mutations.

### Definition of done for this group

-   [ ] All subtasks above are verified.
-   [ ] Relevant tests/evidence are reviewed.
-   [ ] Changes stay within P4-T2 scope.

## T7 --- Audit, Multi-tenancy & Automated Testing

> ضمان العزل والأمان وصحة النتائج وتسجيل الاستعلامات.

-   [ ] حفظ Question و Answer في rag_queries.
-   [ ] حفظ Retrieved Chunk IDs و Filters و Latency و Model.
-   [ ] عدم تخزين Full Prompt إذا احتوى على Secrets.
-   [ ] اختبار Known Question والإجابة المتوقعة والـ Source IDs.
-   [ ] اختبار Irrelevant Question وإرجاع Empty Sources.
-   [ ] اختبار Vendor/SKU Filtering وعدم إرجاع بيانات Vendor آخر.
-   [ ] اختبار Cross-Tenant Retrieval باستخدام Testcontainers.
-   [ ] اختبار Prompt Numbering و No-context Path.
-   [ ] اختبار rag_queries persistence.
-   [ ] اختبار DeterministicLlmGateway بدون API Key.
-   [ ] اختبار Security لكل Endpoint و Roles.
-   [ ] اختبار Chat History Tenant Isolation و Authorization.
-   [ ] اختبار Prompt Injection و No Hallucination و Exact Price.

### Definition of done for this group

-   [ ] All subtasks above are verified.
-   [ ] Relevant tests/evidence are reviewed.
-   [ ] Changes stay within P4-T2 scope.

## T8 --- Final Integration & Completion

> مراجعة المشروع بالكامل وإغلاق التاسك بصورة سليمة.

-   [ ] مراجعة Architecture النهائية وعدم وجود Duplicate Abstractions.
-   [ ] مراجعة جميع Migrations و Indexes و SQL Queries.
-   [ ] مراجعة جميع Security و Multi-tenancy paths.
-   [ ] تشغيل `./mvnw clean verify`.
-   [ ] التأكد من عدم وجود Test Failures أو Unexpected Regressions.
-   [ ] التحقق من DoD: Exact Price + Sources + No Hallucination.
-   [ ] التحقق من Cross-Tenant Isolation.
-   [ ] تشغيل Demo بدون External API Key.
-   [ ] مراجعة Git Diff والتأكد من عدم تعديل ملفات خارج Scope.
-   [ ] تحديث PROGRESS.md بالعناصر التي تم التحقق منها فقط.
-   [ ] إضافة HANDOFF_LOG.md entry تشمل الملفات والتغييرات والانحرافات
    والأسئلة المفتوحة.
-   [ ] التأكد من عدم بدء P5-T1.
-   [ ] إعداد Final Report وانتظار التاسك التالية.

### Definition of done for this group

-   [ ] All subtasks above are verified.
-   [ ] Relevant tests/evidence are reviewed.
-   [ ] Changes stay within P4-T2 scope.

------------------------------------------------------------------------

## Task-level Definition of Done (from P4-T2 spec)

-   [ ] "What did we last pay vendor X for SKU-118?" returns an answer
    with the PO/transcript source and exact price.
-   [ ] Sources are visible in the response and stored.
-   [ ] Unanswerable questions are refused, not hallucinated.
-   [ ] Cross-tenant retrieval test passes.
-   [ ] Demo works without an external API key (stub/template mode).

## Completion Protocol

-   [ ] `./mvnw clean verify` is green (all new tests included).
-   [ ] Every verified DoD item is ticked in `PROGRESS.md`.
-   [ ] Known issues listed in the task file are fixed and tracked.
-   [ ] Cross-tenant isolation test exists for every new table/endpoint,
    where applicable.
-   [ ] `HANDOFF_LOG.md` entry is written.
-   [ ] No P5-T1 implementation has started.

## Notes / Decisions

-   Add audit findings, design decisions, deviations, and unresolved
    questions below.
-   [ ] Audit reviewed and accepted before implementation.
