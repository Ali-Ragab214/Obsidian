الحلقة دي مهمة جدًا لأنها بتنقلنا من مجرد استخدام الـ LLM وإرسال Prompts ليه، إلى بناء تطبيق AI يقدر يفهم بياناتنا ومستنداتنا ويسترجع منها المعلومات المناسبة قبل ما يجاوب المستخدم.

وده بالضبط جوهر الـ **Retrieval Augmented Generation (RAG)**.

هنشرحها من أول الفكرة، مرورًا بالـ Embeddings والـ Vector Databases، لحد ما نبني الـ Flow كامل باستخدام Java وSpring AI، ونفهم كل Class وMethod ودورها في التطبيق.


**From Documents to Embeddings, Vector Stores & Similarity Search**

Spring AI

RAG

Embeddings

Vector Database

Java 21

[Revolutionizing KTP Data Extraction: ID Card OCR with Gemini AI for Indonesia](https://images.openai.com/static-rsc-4/miuHYye0tpfB8WdQiSfAtKd_OqNX62dL3frSEl8gN1t-88kKKn2sVSjnpgfpnZCy8snck1MDJc_P9FkayBCIco148sl8LUVxaYeRVDirEA--mZKT_pPpUM9FVlXo7d2R8-cAPNcsUXLv2yfcxzVl_u2Bm6YnNgrV6mQSmdlm90U?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/revolutionizing-ktp-data-extraction-id-card-ocr-gemini-indra-lesmana-3p60c?utm_source=chatgpt.com)

المصدر الأساسي: الحلقة المرفقة، مع إعادة تنظيم وشرح الأكواد بشكل تعليمي.

**ملحوظة مهمة عن الأكواد:** الحلقة بتستخدم واجهات Spring AI في إصدارها وقت تسجيل الفيديو، ومنها `EmbeddingClient` و`SimpleVectorStore`. هحافظ على نفس الـ APIs والمفاهيم اللي استخدمها المحاضر. بعض التفاصيل قد تختلف في إصدارات Spring AI الأحدث، والأكواد هنا بتوضح الـ Implementation المقصود وليست نقلًا حرفيًا لكل سطر من الفيديو.

# Building RAG Applications with Spring AI

## From Documents to Embeddings, Vector Stores & Similarity Search

---

## 1. Introduction to RAG

### 1.1 The Problem: LLM Knowledge Limitations

قبل ما نفهم RAG، لازم نفهم المشكلة اللي بتحاول تحلها.

الـ Large Language Models زي GPT بتتعلم من كمية ضخمة من البيانات أثناء مرحلة اسمها:

**Training Phase**

لكن فيه مشكلتين أساسيتين:

1. **Knowledge Cutoff:** الموديل عنده تاريخ معين بتنتهي عنده البيانات اللي اتدرب عليها، وبالتالي مش بالضرورة يعرف المعلومات الأحدث.
    
2. **Private Data:** الموديل مش عنده وصول تلقائي للـ Private Documentation أو بيانات شركتك أو الـ Internal Business Information.
    

مثال:

تخيل إن عندك شركة SaaS وعندك Documentation فيها:

- تفاصيل المنتجات.
    
- سياسات الشركة.
    
- أسعار الخدمات.
    
- شروط الاشتراك.
    
- الأسئلة الشائعة.
    

لو سألت GPT:

`What is the refund policy of our company?`

الموديل مش بالضرورة يعرف الإجابة؛ لأن بيانات شركتك مش موجودة في الـ Training Data بتاعته.

طيب نعمل إيه؟

بدل ما نعيد تدريب الموديل على بياناتنا، نقدر نوفر له المعلومات المطلوبة وقت السؤال نفسه.

وده بيقودنا إلى RAG.

### 1.2 What is RAG?

**RAG = Retrieval Augmented Generation**

هو Architecture بتجمع بين حاجتين:

- **Retrieval:** استرجاع المعلومات المناسبة من مصادر البيانات الخاصة بنا.
    
- **Generation:** استخدام الـ LLM لتوليد إجابة اعتمادًا على المعلومات المسترجعة.
    

بمعنى أبسط:

بدل ما نسأل الـ LLM ويجاوب من معرفته فقط، بنبحث الأول في بياناتنا، ونجيب الأجزاء المرتبطة بالسؤال، ونضيفها للـ Prompt.

### 1.3 RAG vs Prompt Stuffing

في الحلقة السابقة، المحاضر شرح Prompt Stuffing.

الفكرة إننا بنضيف Context مباشرة للـ Prompt.

مثال:

```
String context = """
    Our refund policy allows customers to
    request a refund within 30 days.
    """;

String question = "What is the refund policy?";

String prompt = """
    Context:
    %s

    Question:
    %s
    """.formatted(context, question);
```

المشكلة هنا إننا بنضيف الـ Context بالكامل في كل Request.

تخيل عندك PDF مكون من 1000 صفحة!

هل منطقي تبعت كل المحتوى ده للـ LLM مع كل سؤال؟

لا، لأن:

- عدد الـ Tokens هيزيد.
    
- التكلفة هتزيد.
    
- الـ Latency هيزيد.
    
- ممكن نتجاوز الـ Context Window الخاصة بالموديل.
    
- جزء كبير من المعلومات المرسلة مش هيكون له علاقة بالسؤال.
    

الحل إننا نسترجع Relevant Information فقط.

### 1.4 RAG Workflow

الـ RAG عندنا بيتقسم إلى مرحلتين أساسيتين:

**A. Ingestion Phase (Preparation)**

دي المرحلة اللي بنجهز فيها البيانات قبل استقبال الأسئلة:

1. Load Documents.
    
2. Split Documents into Chunks.
    
3. Generate Embeddings.
    
4. Store Embeddings in Vector Store.
    

**B. Retrieval & Generation Phase (Query Time)**

دي المرحلة اللي بتحصل لما المستخدم يسأل سؤال:

1. Receive User Question.
    
2. Generate Query Embedding.
    
3. Perform Similarity Search.
    
4. Retrieve Relevant Documents.
    
5. Build Prompt with Retrieved Context.
    
6. Send Prompt to LLM.
    
7. Return Generated Answer.
    

### 1.5 Architecture Overview

```
             INGESTION PHASE

         PDF / TXT / DOCX Files
                   |
                   v
             DocumentReader
                   |
                   v
             TextSplitter
                   |
                   v
             Document Chunks
                   |
                   v
             Embedding Model
                   |
                   v
              Embeddings
                   |
                   v
              Vector Store
                   |
                   |
          RETRIEVAL PHASE
                   |
                   v
              User Question
                   |
                   v
             Embedding Model
                   |
                   v
             Query Embedding
                   |
                   v
            Similarity Search
                   |
                   v
           Relevant Documents
                   |
                   v
           Prompt + Context
                   |
                   v
                  LLM
                   |
                   v
             Final Answer
```

**الفكرة الأساسية:** إحنا مش بندرب الـ LLM على بياناتنا، إحنا بنوفر له Context مناسب وقت تنفيذ السؤال.

---

## 2. Vector Databases

### 2.1 What is a Vector Database?

الـ Vector Database هي Database متخصصة في تخزين واسترجاع الـ Vectors.

وده مختلف عن الـ Relational Databases التقليدية.

خلينا نقارن:

|Relational Database|Vector Database|
|---|---|
|Stores structured data|Stores vector representations|
|Exact matching|Similarity search|
|SQL queries|Vector similarity queries|
|WHERE name = 'Ali'|Find vectors similar to query vector|
|Rows and columns|Vectors and metadata|

مثال على Relational Database:

```
SELECT *
FROM products
WHERE name = 'Laptop';
```

هنا إحنا بندور على Exact Match.

لكن في Vector Database، ممكن يكون عندنا السؤال:

`Which devices can I use for programming?`

والـ Database ترجع مستند بيتكلم عن:

`High-performance laptops suitable for software development.`

رغم إن الكلمات مش متطابقة، المعنى قريب.

وده اسمه:

**Semantic Similarity Search**

### 2.2 What is a Vector?

الـ Vector هو تمثيل رياضي لمجموعة من القيم الرقمية.

مثلاً:

```
float[] vector = {
    0.12f,
    0.85f,
    -0.34f,
    0.67f
};
```

ده مجرد مثال توضيحي صغير.

في الحقيقة الـ Embedding Model ممكن ينتج Vector يحتوي على مئات أو آلاف الأبعاد.

مثلاً:

```
[0.12, 0.85, -0.34, 0.67, ...]
```

كل قيمة جزء من التمثيل الرقمي للنص.

**مهم:** الـ Vector مش هو النص نفسه، ومش ترجمة مباشرة لكل كلمة إلى رقم.

هو Numerical Representation بيلتقط الأنماط والعلاقات الدلالية للنص.

### 2.3 How Does Similarity Search Work?

خلينا نفترض إن عندنا 3 Documents:

```
Document 1:
Java is a programming language.

Document 2:
Spring Boot simplifies Java backend development.

Document 3:
Paris is the capital of France.
```

المستخدم سأل:

```
How can I build a Java backend application?
```

الـ Embedding Model بيحول السؤال إلى Vector.

وبعدين الـ Vector Database بتقارن Query Vector بالـ Stored Vectors.

النتيجة المتوقعة:

```
Document 1 -> High Similarity
Document 2 -> Very High Similarity
Document 3 -> Low Similarity
```

وبالتالي نرجع أول مستندين مثلًا.

### 2.4 Similarity Metrics

فيه طرق رياضية مختلفة لقياس التشابه بين الـ Vectors.

أشهرها:

**1. Cosine Similarity**

بتقيس مدى التقارب بين اتجاه الـ Vectors.

\frac{A \cdot B}{|A||B|}  
]

كل ما النتيجة تقرب من 1، كل ما الاتجاهين أقرب لبعض.

**2. Euclidean Distance**

بتحسب المسافة الهندسية بين Vector والتاني.

[  
d(A,B)=\sqrt{\sum_{i=1}^{n}(A_i-B_i)^2}  
]

كل ما المسافة تقل، كل ما الـ Vectors أقرب.

**3. Dot Product**

بتحسب حاصل الضرب الداخلي بين الـ Vectors.

اختيار الـ Metric المناسبة بيعتمد على الـ Embedding Model وطريقة تخزين البيانات وإعدادات البحث.

---

## 3. Embeddings API

### 3.1 The Problem: Documents Are Text, Not Vectors

في الجزء السابق عرفنا إن الـ Vector Database بتخزن Vectors.

لكن إحنا عندنا PDFs وText Files.

إزاي نحول النصوص دي إلى Vectors؟

هنا بييجي دور:

**Embeddings API**

الـ Embedding Model بيستقبل Text ويحولها إلى Numerical Vector Representation.

مثال:

```
Input:
"Java is a programming language."

              |
              v

       Embedding Model

              |
              v

Output:
[0.12, 0.85, -0.34, 0.67, ...]
```

### 3.2 Embeddings Example

تخيل عندنا الجمل دي:

```
A: I love programming with Java.

B: Java development is interesting.

C: I enjoy cooking Italian food.
```

الـ Embedding Model هيحول كل جملة إلى Vector.

المتوقع إن:

- A وB يكونوا قريبين نسبيًا.
    
- C تكون أبعد عنهم.
    

لأن A وB بينهم تشابه دلالي متعلق بالـ Programming.

لكن C بتتكلم عن موضوع مختلف.

### 3.3 Embedding Client

في الحلقة المحاضر اتكلم عن `EmbeddingClient`.

ده Interface مسؤول عن التعامل مع Embedding Models وتحويل النصوص إلى Vectors.

Spring AI بيوفر Implementations مختلفة حسب الـ Provider المستخدم.

المحاضر استخدم OpenAI، وبالتالي Spring AI قدر يوفر Implementation المناسبة من خلال الـ Auto-Configuration.

الـ Flow:

```
Your Application
       |
       v
EmbeddingClient
       |
       v
OpenAI Embedding Model
       |
       v
Numerical Vector
```

**فرق مهم:**

- Chat Model: بيولد إجابات نصية.
    
- Embedding Model: بيحول النصوص إلى Vectors.
    

مش كل Model بيعمل نفس الوظيفة.

### 3.4 Why Do We Need Embeddings?

لأننا عايزين نعمل Semantic Search مش مجرد Keyword Search.

مثال:

```
Stored Document:
"Customers can request their money back
within thirty days."
```

User Query:

```
"How long do I have to get a refund?"
```

رغم اختلاف الكلمات، المعنى واحد تقريبًا.

الـ Embeddings بتساعدنا نكتشف العلاقة الدلالية دي.

---

## 4. Project Setup

### 4.1 What Are We Building?

المحاضر بنى تطبيق FAQ عن دورة الألعاب الأولمبية في باريس 2024.

الهدف إننا نسأل أسئلة عن معلومات موجودة في ملف FAQ، والـ LLM يجيب اعتمادًا على الملف.

مثال:

```
Question:
How can I buy tickets for the Olympic Games in Paris?

Answer:
The tickets can be purchased through
the official ticketing website...
```

### 4.2 Dependencies

المحاضر استخدم Spring Initializr واختار:

- Maven
    
- Java 21
    
- Spring Web
    
- Spring AI OpenAI
    

في إصدارات Spring AI الحديثة، الـ Dependency Names وإعدادات الـ APIs ممكن تختلف، لكن الـ Concept واحد.

### 4.3 Configuration

ملف:

`application.properties`

```
spring.ai.openai.api-key=${OPENAI_API_KEY}

spring.ai.openai.chat.options.model=gpt-4
```

**OPENAI_API_KEY**

بنخزن الـ API Key في Environment Variable بدل ما نحطه مباشرة في الكود أو GitHub.

مثال على Linux:

```
export OPENAI_API_KEY="your-api-key"
```

**Why Environment Variables?**

لأن الـ API Key يعتبر Secret، ومينفعش يتنشر في Public Repository.

### 4.4 Project Structure

```
src/
 └── main/
     ├── java/
     │   └── com/example/faq/
     │       ├── config/
     │       │   └── RagConfiguration.java
     │       │
     │       └── controller/
     │           └── FaqController.java
     │
     └── resources/
         ├── docs/
         │   └── olympic-faq.txt
         │
         ├── prompts/
         │   └── rag-prompt-template.st
         │
         ├── data/
         │   └── vector-store.json
         │
         └── application.properties
```

عندنا 3 ملفات أساسية:

1. `olympic-faq.txt`: مصدر المعلومات.
    
2. `rag-prompt-template.st`: تعليمات الـ LLM وطريقة بناء الـ Prompt.
    
3. `vector-store.json`: تخزين الـ Vectors والـ Documents في الـ Simple Vector Store.
    

---

## 5. Configuring the Vector Store

### 5.1 What Is a Vector Store?

الـ Vector Store هو Abstraction في Spring AI للتعامل مع تخزين واسترجاع الـ Documents باستخدام الـ Embeddings.

بدل ما نتعامل مع كل Vector Database بطريقة مختلفة، Spring AI بيوفر Interface موحد اسمه:

`VectorStore`

ومن خلاله نقدر نتعامل مع Implementations مختلفة.

أمثلة:

- SimpleVectorStore
    
- PgVectorStore
    
- Chroma
    
- Milvus
    
- Pinecone
    

المحاضر استخدم SimpleVectorStore.

### 5.2 Why SimpleVectorStore?

لأنه Implementation بسيطة ومناسبة للتعليم والتجارب.

في الحلقة استخدمنا JSON File عشان نخزن البيانات.

مميزاته:

- سهل في الإعداد.
    
- مش محتاج Database Server.
    
- مناسب لفهم RAG.
    
- بيوفر Persistence من خلال File.
    

لكن مش مناسب باعتباره حل Production حقيقي لتطبيق كبير.

في Production ممكن نستخدم PostgreSQL مع pgvector.

### 5.3 RagConfiguration

هنبدأ بإنشاء Configuration Class مسؤولة عن تجهيز الـ Vector Store.

```
@Configuration
public class RagConfiguration {

    private static final Logger log =
            LoggerFactory.getLogger(RagConfiguration.class);

    @Value("classpath:/docs/olympic-faq.txt")
    private Resource faq;

    @Value("vector-store.json")
    private String vectorStoreName;

}
```

**@Configuration**

بتخلي Spring يتعامل مع الكلاس باعتباره Configuration Class.

يعني الكلاس ده ممكن يحتوي على Methods عليها `@Bean`، والـ Objects اللي بترجعها بتتسجل داخل Spring Container.

**@Value**

بتستخدم لحقن Values من الـ Properties أو Resource Locations.

هنا:

```
@Value("classpath:/docs/olympic-faq.txt")
private Resource faq;
```

بنطلب من Spring يجيب الملف الموجود داخل Classpath ويحوله إلى Resource Object.

**Resource**

Interface في Spring للتعامل مع مصادر البيانات المختلفة، زي:

- Classpath Resources.
    
- File System Resources.
    
- URL Resources.
    

الفكرة إننا بنتعامل مع مصدر الملف عن طريق Abstraction بدل ما نربط الكود بنوع تخزين معين.

### 5.4 Creating the Embedding Client

المحاضر احتاج Embedding Client عشان يحول النصوص إلى Vectors.

```
@Bean
public VectorStore vectorStore(EmbeddingClient embeddingClient) {

    SimpleVectorStore vectorStore =
            new SimpleVectorStore(embeddingClient);

    return vectorStore;
}
```

الـ `EmbeddingClient` هنا بيتم حقنه عن طريق Spring Dependency Injection.

إزاي Spring عرف يجيب Implementation؟

لأننا أضفنا OpenAI Dependency، وSpring AI جهز الـ Embedding Implementation المناسبة من خلال Auto-Configuration.

بالتالي مش محتاجين نعمل `new` للـ Embedding Client بأنفسنا.

**ملاحظة:** ده الشكل المفاهيمي للـ Bean في الحلقة؛ لسه هنضيف منطق تحميل أو إنشاء الـ Vector Store في الأجزاء التالية.

---

## 6. Persistent Vector Store

### 6.1 What Is Persistence?

لما نعمل Embeddings للمستندات ونخزنها في Vector Store، مش عايزين نعيد العملية دي كل مرة التطبيق يعمل Startup.

ليه؟

لأن العملية بتستهلك:

- API Calls.
    
- Tokens / Processing.
    
- Time.
    
- Money.
    

فالمحاضر استخدم JSON File لحفظ البيانات.

### 6.2 Building the File Path

```
@Value("vector-store.json")
private String vectorStoreName;

private File getVectorStoreFile() {

    Path path = Paths.get(
        "src",
        "main",
        "resources",
        "data"
    );

    String absolutePath = path.toFile()
            .getAbsolutePath()
            + "/"
            + vectorStoreName;

    return new File(absolutePath);
}
```

**Paths.get()**

بتنشئ Path من مجموعة أجزاء.

**toFile()**

بتحول الـ Path إلى File.

**getAbsolutePath()**

بترجع المسار الكامل للملف.

**new File()**

بتنشئ Java File Reference للمسار المحدد.

مهم: إنشاء File Object مش معناه إن الملف اتعمل فعليًا على الـ Disk.

### 6.3 Loading an Existing Vector Store

الـ Flow عندنا:

```
Does vector-store.json exist?
             |
       +-----+-----+
       |           |
      YES          NO
       |           |
       v           v
    Load File   Read Documents
       |           |
       |           v
       |       Split Documents
       |           |
       |           v
       |       Generate Embeddings
       |           |
       |           v
       |       Save Vector Store
       |           |
       +-----+-----+
             |
             v
       Return VectorStore
```

الكود المفاهيمي:

```
File vectorStoreFile = getVectorStoreFile();

if (vectorStoreFile.exists()) {

    log.info("Loading existing vector store");

    vectorStore.load(vectorStoreFile);

} else {

    log.info("Creating new vector store");

    // Read, split, embed and save documents.
}
```

**vectorStore.load(file)**

بتحمل الـ Stored Vectors والـ Documents من الملف الموجود.

**ليه بنعمل Check؟**

عشان نتجنب إعادة إنشاء Embeddings كل مرة التطبيق يبدأ فيها.

لكن خد بالك: لو محتوى الملف الأصلي اتغير، مجرد وجود JSON File مش كفاية عشان نعرف إن الـ Vector Store لسه محدث. محتاجين آلية لإعادة الـ Ingestion عند تغيير المستندات.

---

## 7. Document Processing

### 7.1 What Is a Document in Spring AI?

Spring AI عنده Class اسمه:

`Document`

الـ Document عبارة عن Container بيحتوي على:

- Content: النص نفسه.
    
- Metadata: معلومات إضافية عن النص.
    
- Unique ID: معرف المستند.
    
- Optional Embedding: التمثيل الرقمي للنص.
    

مثال:

```
Document document = new Document(
    "Java is a programming language."
);
```

وممكن نضيف Metadata:

```
document.getMetadata().put(
    "file_name",
    "java-guide.txt"
);
```

الـ Metadata مش هي نفس الـ Content.

مثلاً:

```
Content:
Java is a programming language.

Metadata:
{
    "file_name": "java-guide.txt",
    "category": "programming"
}
```

الـ Metadata مفيدة في الـ Filtering والـ Tracking ومعرفة مصدر المعلومات المسترجعة.

### 7.2 TextReader

إحنا عندنا ملف:

`olympic-faq.txt`

محتاجين نقرأ محتواه ونحوله إلى Documents.

Spring AI بيوفر `TextReader` للغرض ده.

```
TextReader textReader = new TextReader(faq);
```

هنا مررنا الـ Resource اللي حقنناه في الـ Configuration.

### 7.3 Adding Custom Metadata

```
textReader.getCustomMetadata().put(
    "file_name",
    "olympic-faq.txt"
);
```

بنضيف Metadata مخصصة للـ Documents اللي هيتم إنشاؤها من الملف.

ليه؟

عشان نعرف كل Document جه من أنهي Source.

تخيل إن عندنا 100 ملف، والـ Vector Store رجع Document معين.

وجود Metadata هيساعدنا نعرف مصدره.

### 7.4 Reading Documents

```
List<Document> documents = textReader.get();
```

الـ `get()` بتقرأ البيانات وترجع List من Documents.

دلوقتي عندنا المحتوى في شكل Spring AI Documents.

لكن لسه فيه مشكلة مهمة.

ممكن يكون عندنا Document ضخم جدًا.

هل نقدر نبحث فيه بكفاءة ونتعامل مع كل المحتوى كقطعة واحدة؟

هنا بييجي دور Chunking.

---

## 8. Document Chunking

### 8.1 What Is Chunking?

الـ Chunking هو تقسيم المستندات الكبيرة إلى أجزاء أصغر.

بدل ما نخزن ملف كامل على إنه Document واحد، بنقسمه إلى مجموعة Documents أصغر.

مثال:

```
Original Document
       |
       v
+----------------------+
| Chunk 1              |
| Introduction to Java |
+----------------------+

+----------------------+
| Chunk 2              |
| Java OOP Concepts    |
+----------------------+

+----------------------+
| Chunk 3              |
| Spring Boot          |
+----------------------+
```

### 8.2 Why Do We Need Chunking?

**1. Better Retrieval**

لو المستخدم سأل عن Java OOP، مش محتاجين نرجع له الملف كله.

نرجع الـ Chunk المرتبط بالسؤال.

**2. Context Window**

الـ LLM عنده حد أقصى للـ Tokens اللي يقدر يستقبلها.

الـ Chunks بتساعدنا نتحكم في حجم المعلومات اللي بنبعتها.

**3. Better Semantic Search**

بدل ما نعمل Embedding لمستند ضخم فيه مواضيع مختلفة، بنعمل Embeddings لأجزاء أصغر وأكثر تركيزًا.

### 8.3 TextSplitter

Spring AI بيوفر `TextSplitter` لتقسيم المستندات.

```
TextSplitter textSplitter = new TokenTextSplitter();

List<Document> splitDocuments =
        textSplitter.apply(documents);
```

خلينا نفهم كل جزء.

**TokenTextSplitter**

بيستخدم Token-Based Strategy لتقسيم الـ Documents.

يعني التقسيم بيكون مبني على عدد الـ Tokens بدل الاعتماد فقط على عدد الحروف.

**apply(documents)**

بتستقبل List من Documents، وتطبق عليها عملية التقسيم، وترجع List جديدة من Documents الأصغر.

مثال توضيحي:

```
Before:

Document 1:
[ A very large document containing
  10,000 tokens ]

After:

Document 1 -> 500 tokens
Document 2 -> 500 tokens
Document 3 -> 500 tokens
...
```

الأرقام هنا للتوضيح وليست إعدادات المحاضر.

### 8.4 Chunk Size and Overlap

في تصميم RAG عملي، فيه إعدادين مهمين:

**Chunk Size**

حجم كل Chunk.

لو الـ Chunk كبير جدًا:

- ممكن يحتوي على معلومات غير مرتبطة ببعض.
    
- الاسترجاع يبقى أقل دقة.
    

لو صغير جدًا:

- ممكن نفقد Context مهم.
    
- المعلومة ممكن تتقسم بطريقة تضر معناها.
    

**Chunk Overlap**

جزء من النص بيتكرر بين الـ Chunks المتجاورة.

مثال:

```
Chunk 1:
Java is a programming language.
It supports object-oriented programming.

Chunk 2:
It supports object-oriented programming.
It is widely used in backend systems.
```

الجزء المتكرر بيساعدنا نحافظ على Context عند حدود التقسيم.

**ملحوظة:** الحلقة استخدمت TokenTextSplitter، لكنها لم تدخل في ضبط Chunk Size وOverlap بالتفصيل.

---

## 9. Generating and Storing Embeddings

بعد ما جهزنا الـ Split Documents، نقدر نضيفها إلى Vector Store.

### 9.1 Adding Documents

```
vectorStore.add(splitDocuments);
```

إيه اللي بيحصل هنا؟

في الـ Flow المعتاد:

1. Spring AI يستقبل الـ Documents.
    
2. يرسل محتواها إلى Embedding Model.
    
3. يستقبل Embeddings.
    
4. يخزن الـ Documents مع التمثيلات الرقمية والـ Metadata داخل Vector Store.
    

إحنا مش بنحول كل Document إلى Vector يدويًا.

الـ Vector Store بيتعامل مع الـ Embedding Integration.

### 9.2 Saving the Vector Store

```
vectorStore.save(vectorStoreFile);
```

في الـ SimpleVectorStore المستخدم في الحلقة، بنحفظ البيانات داخل JSON File.

النتيجة إن عندنا:

```
vector-store.json
```

يحتوي على المعلومات اللازمة لإعادة تحميل الـ Vector Store.

### 9.3 What Does the Stored Data Look Like?

المحاضر فتح JSON File بعد تشغيل التطبيق.

وقدر يشوف:

- Content.
    
- Embedding.
    
- Metadata.
    

شكل مبسط للتوضيح:

```
{
  "content": "Java is a programming language.",
  "metadata": {
    "file_name": "java-guide.txt"
  },
  "embedding": [
    0.12,
    0.85,
    -0.34,
    0.67
  ]
}
```

القيم هنا توضيحية وليست Embeddings حقيقية.

**النقطة المهمة:** الـ Vector Store مش مجرد مكان بنخزن فيه النصوص، هو مكان بنخزن فيه الـ Vector Representations المرتبطة بالمستندات عشان نقدر نعمل Semantic Search.

### 9.4 Complete Ingestion Configuration

تجميع للـ Flow اللي المحاضر نفذه:

```
@Configuration
public class RagConfiguration {

    private static final Logger log =
            LoggerFactory.getLogger(RagConfiguration.class);

    @Value("classpath:/docs/olympic-faq.txt")
    private Resource faq;

    @Value("vector-store.json")
    private String vectorStoreName;

    @Bean
    public VectorStore vectorStore(
            EmbeddingClient embeddingClient) {

        SimpleVectorStore vectorStore =
                new SimpleVectorStore(embeddingClient);

        File vectorStoreFile = getVectorStoreFile();

        if (vectorStoreFile.exists()) {

            log.info("Loading existing vector store");

            vectorStore.load(vectorStoreFile);

        } else {

            log.info("Creating new vector store");

            TextReader textReader =
                    new TextReader(faq);

            textReader.getCustomMetadata().put(
                    "file_name",
                    "olympic-faq.txt"
            );

            List<Document> documents =
                    textReader.get();

            TextSplitter textSplitter =
                    new TokenTextSplitter();

            List<Document> splitDocuments =
                    textSplitter.apply(documents);

            vectorStore.add(splitDocuments);

            vectorStore.save(vectorStoreFile);
        }

        return vectorStore;
    }

    private File getVectorStoreFile() {

        Path path = Paths.get(
                "src",
                "main",
                "resources",
                "data"
        );

        String absolutePath =
                path.toFile().getAbsolutePath()
                + "/"
                + vectorStoreName;

        return new File(absolutePath);
    }
}
```

الكود ده بيجمع المراحل اللي شرحناها:

- Read.
    
- Split.
    
- Embed.
    
- Store.
    
- Load.
    

ملاحظة تنفيذية: ده إعادة بناء تعليمية للـ Flow في الحلقة، وقد تحتاج تكييف الـ Constructors والـ Imports حسب إصدار Spring AI. كمان لازم مجلد `data` يكون موجودًا قبل الحفظ.

---

## 10. RAG Prompt Template

### 10.1 What Is a Prompt Template?

الـ Prompt Template عبارة عن قالب Prompt بنحدد فيه تعليمات ثابتة، ونسيب أماكن لمتغيرات هنضيفها وقت التنفيذ.

بدل ما نكتب Prompt كامل داخل Java Code، بنخليه في ملف خارجي.

المحاضر أنشأ:

`rag-prompt-template.st`

المحتوى:

```
You are a helpful assistant conversing
with the user about the subjects contained
in this set of documents.

Use the information from the document section
to provide accurate answers.

If you're unsure about the answer found
in the document section, simply state
that you don't know the answer.

Question:
{input}

Documents:
{documents}
```

عندنا متغيرين:

**{input}**

السؤال اللي المستخدم بعته.

**{documents}**

المعلومات اللي رجعت من الـ Similarity Search.

### 10.2 Why Externalize Prompts?

فصل الـ Prompt عن Java Code بيساعد في:

- تعديل تعليمات الموديل بدون تعديل منطق الـ Controller.
    
- إعادة استخدام الـ Prompt.
    
- تنظيم الـ Prompts في ملفات مستقلة.
    
- تسهيل مراجعتها وتطويرها.
    

### 10.3 Grounding the LLM

لاحظ الجملة:

`Use the information from the document section to provide accurate answers.`

دي مهمة جدًا.

إحنا بنوجه الـ LLM إنه يعتمد على المعلومات اللي استرجعناها.

وكمان بنقوله:

`If you're unsure ... simply state that you don't know the answer.`

الهدف تقليل الـ Hallucinations، يعني إنه يخترع إجابة غير مدعومة بالمستندات.

لكن مهم نفهم إن Prompt Instructions مش ضمان كامل ضد الـ Hallucinations.

---

## 11. Creating the REST Controller

### 11.1 What Does the Controller Do?

دلوقتي خلصنا تجهيز الـ Vector Store.

محتاجين REST API تستقبل سؤال المستخدم وتنفذ الـ RAG Workflow.

الـ Controller هيكون مسؤول عن:

1. استقبال السؤال.
    
2. البحث عن المستندات المشابهة.
    
3. استخراج محتوى المستندات.
    
4. تجهيز الـ Prompt.
    
5. استدعاء Chat Model.
    
6. إرجاع الإجابة.
    

### 11.2 Dependency Injection

المحاضر استخدم:

- ChatClient.
    
- VectorStore.
    
- Resource containing Prompt Template.
    

شكل الكلاس:

```
@RestController
@RequestMapping("/faq")
public class FaqController {

    private final ChatClient chatClient;
    private final VectorStore vectorStore;

    @Value("classpath:/prompts/rag-prompt-template.st")
    private Resource ragPromptTemplate;

    public FaqController(
            ChatClient.Builder chatClientBuilder,
            VectorStore vectorStore) {

        this.chatClient = chatClientBuilder.build();
        this.vectorStore = vectorStore;
    }
}
```

**ChatClient**

واجهة عالية المستوى للتعامل مع الـ Chat Models في Spring AI.

بتساعدنا نبني Requests ونحدد الـ Prompt ونستقبل الـ Response.

**VectorStore**

الـ Abstraction اللي بنتعامل من خلالها مع الـ Vector Database.

لاحظ إننا بنحقن `VectorStore` مش `SimpleVectorStore`.

ليه؟

لأننا عايزين الـ Controller يعتمد على Interface مش Implementation معينة.

بالتالي ممكن نغير الـ SimpleVectorStore إلى PgVectorStore مستقبلًا مع الحفاظ على نفس فكرة التعامل في الـ Controller.

---

## 12. Similarity Search

### 12.1 What Is Similarity Search?

دي أهم خطوة في الـ Retrieval Phase.

إحنا عندنا User Question وعايزين نجيب المستندات الأكثر ارتباطًا بيه.

مثال:

```
User Question:

How can I buy tickets for the Olympic Games in Paris?
```

الـ Vector Store بيعمل Search بناءً على التشابه الدلالي.

مش مجرد البحث عن نفس الكلمات.

### 12.2 Performing Similarity Search

المحاضر استخدم Similarity Search مع تحديد عدد النتائج إلى 2.

في الشكل التعليمي المستخدم في الحلقة:

```
SearchRequest searchRequest =
        SearchRequest.query(message)
                .withTopK(2);

List<Document> similarDocuments =
        vectorStore.similaritySearch(searchRequest);
```

**SearchRequest**

بيمثل إعدادات عملية البحث.

**query(message)**

السؤال اللي عايزين نبحث باستخدامه.

**withTopK(2)**

عايزين أفضل مستندين من حيث التشابه.

**similaritySearch()**

بتنفذ البحث وترجع Documents الأكثر ارتباطًا بالسؤال.

### 12.3 What Is Top-K?

الـ K هنا عدد النتائج اللي عايزين نرجعها.

مثلاً:

```
Top-K = 2

Search Results:

1. Document A -> Similarity: 0.94
2. Document B -> Similarity: 0.89
```

الأرقام مجرد مثال.

لو استخدمنا:

```
.withTopK(5)
```

هنطلب أفضل 5 نتائج.

لكن مش معنى إننا زودنا K إن الجودة هتزيد دائمًا.

لأن زيادة عدد المستندات ممكن تضيف معلومات غير ضرورية للـ Context.

### 12.4 Converting Documents to Context

بعد البحث، عندنا:

```
List<Document> similarDocuments;
```

لكن الـ Prompt محتاج محتوى نصي.

بالتالي بنحول الـ Documents إلى List من Strings.

```
List<String> contextList = similarDocuments
        .stream()
        .map(Document::getContent)
        .toList();
```

نفهم الـ Stream:

**stream()**

بنحول الـ List إلى Stream عشان نقدر نعمل Processing.

**map(Document::getContent)**

بنستخرج الـ Content من كل Document.

**toList()**

بنحول النتيجة إلى List جديدة.

مثال:

```
Before:

[
  Document(content="Ticket information..."),
  Document(content="Official ticket website...")
]

After:

[
  "Ticket information...",
  "Official ticket website..."
]
```

---

## 13. Building the Final Prompt

### 13.1 Preparing Prompt Parameters

عندنا Prompt Template فيه متغيرين:

```
{input}
{documents}
```

محتاجين نملأهم بالقيم المناسبة.

المحاضر استخدم Map لتجهيز Parameters.

```
Map<String, Object> promptParameters =
        new HashMap<>();

promptParameters.put("input", message);

promptParameters.put(
        "documents",
        String.join("\n", contextList)
);
```

**input**

السؤال اللي المستخدم سأله.

**documents**

الـ Context المسترجع من الـ Vector Store.

### 13.2 Why String.join()?

```
String.join("\n", contextList)
```

بتجمع كل النصوص الموجودة في الـ List داخل String واحدة.

وبتحط New Line بين كل Document والتاني.

مثال:

```
Document 1 content...

Document 2 content...

Document 3 content...
```

بدل ما نسيب الـ Documents منفصلة، بنجمعها عشان نحطها في Prompt واحد.

### 13.3 Creating the Prompt

في الـ API المستخدم في الحلقة، بنقرأ الـ Resource وننشئ PromptTemplate.

```
PromptTemplate promptTemplate =
        new PromptTemplate(ragPromptTemplate);

Prompt prompt =
        promptTemplate.create(promptParameters);
```

**PromptTemplate**

مسؤول عن التعامل مع الـ Template والـ Variables.

**create()**

بتستبدل الـ Placeholders بالقيم الموجودة في الـ Map.

النتيجة Prompt جاهز للإرسال إلى Chat Model.

مثال:

```
You are a helpful assistant...

Question:
How can I buy tickets for the Olympic Games?

Documents:
Tickets can be purchased through...
The official ticketing website is...
```

---

## 14. Calling the LLM Using ChatClient

بعد ما جهزنا الـ Prompt، نقدر نبعته للـ LLM.

```
String answer = chatClient.prompt(prompt)
        .call()
        .content();
```

نفهم الـ Chain:

**chatClient.prompt(prompt)**

بنحدد الـ Prompt اللي عايزين نبعتُه.

**call()**

بننفذ الطلب بشكل Synchronous.

**content()**

بنستخرج محتوى الإجابة كنص String.

الـ Flow:

```
Prepared Prompt
      |
      v
  ChatClient
      |
      v
   Chat Model
      |
      v
  LLM Response
      |
      v
    String
```

### 14.1 Complete Controller

ده تجميع تعليمي للخطوات اللي شرحها المحاضر:

```
@RestController
@RequestMapping("/faq")
public class FaqController {

    private final ChatClient chatClient;
    private final VectorStore vectorStore;

    @Value("classpath:/prompts/rag-prompt-template.st")
    private Resource ragPromptTemplate;

    public FaqController(
            ChatClient.Builder chatClientBuilder,
            VectorStore vectorStore) {

        this.chatClient = chatClientBuilder.build();
        this.vectorStore = vectorStore;
    }

    @GetMapping
    public String faq(
            @RequestParam(defaultValue =
                    "How can I buy tickets for the Olympic Games in Paris?")
            String message) {

        // 1. Search for relevant documents

        SearchRequest searchRequest =
                SearchRequest.query(message)
                        .withTopK(2);

        List<Document> similarDocuments =
                vectorStore.similaritySearch(searchRequest);

        // 2. Extract document contents

        List<String> contextList =
                similarDocuments.stream()
                        .map(Document::getContent)
                        .toList();

        // 3. Prepare prompt parameters

        Map<String, Object> promptParameters =
                new HashMap<>();

        promptParameters.put("input", message);

        promptParameters.put(
                "documents",
                String.join("\n", contextList)
        );

        // 4. Build prompt

        PromptTemplate promptTemplate =
                new PromptTemplate(ragPromptTemplate);

        Prompt prompt =
                promptTemplate.create(promptParameters);

        // 5. Call LLM

        return chatClient.prompt(prompt)
                .call()
                .content();
    }
}
```

ملاحظة: ده شكل تجميعي تعليمي متوافق مع أسلوب الـ APIs في الحلقة، وليس نسخة مضمونة للتشغيل دون تعديل على كل إصدار من Spring AI. كذلك في تطبيق Production يفضل استخدام POST مع DTO بدل تمرير سؤال طويل في GET Request.

---

## 15. Testing the Application

### 15.1 Starting the Application

لما نشغل التطبيق لأول مرة:

1. Spring بيكتشف الـ Configuration Class.
    
2. بيبدأ إنشاء الـ VectorStore Bean.
    
3. بيتأكد هل ملف JSON موجود.
    
4. لو مش موجود، بيقرأ ملف FAQ.
    
5. بيقسم المستندات إلى Chunks.
    
6. بيعمل Embeddings.
    
7. بيحفظ النتائج في JSON File.
    

بعد كده الـ Controller يقدر يستخدم الـ Vector Store عن طريق Dependency Injection.

### 15.2 Testing with HTTPie

المحاضر استخدم HTTPie لإرسال Requests.

مثال:

```
http :8080/faq
```

ده هيبعت Request باستخدام السؤال الافتراضي.

وممكن نبعت سؤال مختلف:

```
http ":8080/faq?message=How many sports are included in the 2024 Olympics?"
```

وممكن نستخدم curl:

```
curl "http://localhost:8080/faq?message=How%20can%20I%20buy%20tickets%20for%20the%20Olympics"
```

### 15.3 First Test: Ticket Question

السؤال:

```
How can I buy tickets for the Olympic Games in Paris?
```

التطبيق هيعمل:

```
Question
   |
   v
Similarity Search
   |
   v
Retrieve Ticket Documents
   |
   v
Build Prompt
   |
   v
Chat Model
   |
   v
Answer About Ticket Purchasing
```

المحاضر حصل على إجابة بتوضح إن التذاكر ممكن شراؤها من خلال الموقع الرسمي للتذاكر.

### 15.4 Second Test: Counting Olympic Sports

المحاضر جرب سؤال مختلف:

```
How many sports are included in the 2024 Olympics?
```

الـ LLM رجع قائمة بالرياضات الموجودة في المستندات، لكنه لم يقدم عددًا محددًا.

ليه؟

لأن الـ Prompt والـ Retrieved Context مش بالضرورة بيقدموا للموديل قائمة منظمة أو عددًا صريحًا.

وده بيوضح نقطة مهمة:

**LLM Generation is not a substitute for deterministic business logic.**

لو إحنا محتاجين Count دقيق:

- ممكن نستخدم Output Parser عشان نستخرج List من Strings.
    
- نعمل Counting باستخدام Java.
    
- أو نستخدم Structured Output لو عايزين نتيجة منظمة.
    

مثال:

```
List<String> sports = List.of(
    "Swimming",
    "Athletics",
    "Football",
    "Basketball"
);

int sportsCount = sports.size();

System.out.println(sportsCount);
```

هنا Java بتعمل Counting بشكل Deterministic بدل الاعتماد على إن الـ LLM يعد العناصر صح.

---

## 16. Output Parsers (Connection to Previous Episode)

المحاضر أشار في نهاية الحلقة إلى Output Parsers.

إحنا في المثال استخدمنا:

```
.content()
```

وبالتالي النتيجة عبارة عن String.

لكن ممكن نحتاج نرجع:

- List.
    
- Map.
    
- Java Object.
    
- Java Record.
    

مثال على Record:

```
public record OlympicAnswer(
        String answer,
        List<String> sports
) {
}
```

الفكرة إننا ممكن نستخدم Structured Output وOutput Converters عشان نحدد شكل النتيجة بدل ما نستقبل نص غير منظم.

**مهم:** Output Parser بيحل مشكلة شكل الـ Output، لكنه مش بديل عن تنفيذ الحسابات الدقيقة في Java.

---

## 17. Complete RAG Workflow — Final Recap

خلينا نربط كل حاجة ببعض.

### Phase A: Ingestion

دي بتحصل عند تجهيز البيانات:

|Step|Component|Responsibility|
|---|---|---|
|1|Resource|Access source file|
|2|TextReader|Read file content|
|3|Document|Represent content and metadata|
|4|TextSplitter|Split large documents|
|5|EmbeddingClient|Convert text into vectors|
|6|VectorStore|Store documents and embeddings|
|7|Save|Persist the vector store|

### Phase B: Retrieval & Generation

دي بتحصل عند استقبال سؤال المستخدم:

|Step|Component|Responsibility|
|---|---|---|
|1|REST Controller|Receive user question|
|2|VectorStore|Search for relevant documents|
|3|Similarity Search|Retrieve Top-K documents|
|4|Stream API|Extract document content|
|5|PromptTemplate|Build contextual prompt|
|6|ChatClient|Send prompt to LLM|
|7|LLM|Generate final answer|

### The Complete Architecture

```
                 INGESTION
                    |
            Source Documents
                    |
                    v
               TextReader
                    |
                    v
                Documents
                    |
                    v
               TextSplitter
                    |
                    v
                Chunks
                    |
                    v
              Embedding Model
                    |
                    v
               VectorStore
                    |
             Persisted Storage
                    |
                    |
====================================
                    |
              QUERY TIME
                    |
                    v
               User Query
                    |
                    v
              Vector Search
                    |
                    v
            Relevant Documents
                    |
                    v
              PromptTemplate
                    |
                    v
                ChatClient
                    |
                    v
                   LLM
                    |
                    v
              Final Response
```

---

## 18. Important Concepts to Remember

|Concept|Meaning|
|---|---|
|RAG|Retrieval Augmented Generation|
|Embedding|Numerical representation of text|
|Vector|Collection of numerical values|
|Vector Database|Database designed for vector storage and similarity search|
|Semantic Search|Search based on meaning|
|Document|Content + Metadata + ID|
|Chunking|Splitting large documents into smaller parts|
|TextSplitter|Component responsible for splitting documents|
|EmbeddingClient|Interface for generating embeddings in the episode's API|
|VectorStore|Abstraction for vector storage and retrieval|
|SimpleVectorStore|Educational vector store implementation|
|Persistence|Saving data for future application restarts|
|Similarity Search|Finding documents similar to a query|
|Top-K|Number of search results to retrieve|
|PromptTemplate|Reusable prompt containing placeholders|
|ChatClient|High-level API for interacting with chat models|
|Context|Relevant information supplied to the LLM|
|Hallucination|Generating unsupported or incorrect information|

---

## 19. Production Considerations

الحلقة استخدمت SimpleVectorStore بهدف التعليم، لكن لما ننتقل لتطبيق حقيقي لازم نفكر في شوية نقاط.

### 19.1 Use a Real Vector Database

بدل JSON File ممكن نستخدم:

- PostgreSQL + pgvector.
    
- Pinecone.
    
- Milvus.
    
- Chroma.
    

### 19.2 Chunking Strategy

اختيار Chunk Size وOverlap مهم جدًا لجودة الـ Retrieval.

### 19.3 Metadata Filtering

مش كل البحث لازم يكون Semantic فقط.

ممكن نستخدم Metadata عشان نفلتر النتائج.

مثلاً:

```
tenant_id = 10
document_type = "CONTRACT"
```

وده مهم جدًا في تطبيقات Multi-Tenant SaaS، عشان نضمن إننا منرجعش بيانات Tenant لمستخدم تابع لـ Tenant تاني.

### 19.4 Similarity Threshold

ممكن نحدد Minimum Similarity Threshold.

يعني لو مفيش Document قريب بدرجة كافية من السؤال، نرفض الاعتماد على النتائج الضعيفة بدل ما نبعت Context غير مرتبط للـ LLM.

### 19.5 Document Updates

لازم يكون عندنا آلية لتحديث أو حذف الـ Embeddings لما المستند الأصلي يتغير.

مجرد وجود Vector Store File مش معناه إن محتواه أحدث نسخة من المستندات.

### 19.6 Security

في تطبيقات الشركات لازم نراعي:

- Tenant Isolation.
    
- Document-level Authorization.
    
- Access Control.
    
- Data Privacy.
    
- Prompt Injection داخل المستندات.
    
- عدم كشف معلومات غير مسموح للمستخدم بالوصول ليها.
    

---

## 20. Key Takeaways

1. الـ LLM مش بالضرورة يعرف بياناتنا الخاصة أو أحدث المعلومات.
    
2. Prompt Stuffing مناسب لما يكون الـ Context صغير.
    
3. RAG بيخلينا نسترجع المعلومات المرتبطة بالسؤال بدل إرسال كل المستندات.
    
4. Embeddings بتحول النصوص إلى Numerical Vectors.
    
5. Vector Databases بتوفر Similarity Search بدل الاعتماد فقط على Exact Matching.
    
6. Chunking بيساعدنا نقسم المستندات الكبيرة إلى أجزاء قابلة للاسترجاع.
    
7. Spring AI بيوفر Abstractions زي `VectorStore` للتعامل مع مصادر تخزين مختلفة.
    
8. `SimpleVectorStore` مناسب للتعلم، لكن مش الاختيار المعتاد لتطبيق Production كبير.
    
9. الـ Retrieval بيحصل قبل الـ Generation.
    
10. الـ LLM بيستخدم الـ Retrieved Context لتوليد الإجابة.
    
11. Output Parsers بتساعدنا نتحكم في شكل النتيجة، لكن الحسابات الدقيقة يفضل تنفيذها في Java.
    
12. RAG مش مجرد Vector Database؛ هو Workflow كامل من Data Ingestion لحد Answer Generation.
    

---

## 21. Further Learning

بعد الحلقة دي، فيه مواضيع مهمة جدًا تستحق الدراسة:

- Embedding Models vs Chat Models.
    
- Tokenization and Token Limits.
    
- Chunking Strategies.
    
- Cosine Similarity and Vector Search.
    
- pgvector and PostgreSQL.
    
- Metadata Filtering.
    
- Hybrid Search (Keyword + Semantic).
    
- Reranking.
    
- RAG Evaluation.
    
- Multi-Tenant RAG Architecture.
    
- Document Ingestion Pipelines.
    
- Advanced Retrieval Strategies.
    

**Final Mental Model:**

RAG مش معناه إننا بندرب الموديل على بياناتنا.

إحنا بنعمل Indexing لبياناتنا باستخدام Embeddings، وبنسترجع الأجزاء المرتبطة بالسؤال وقت التنفيذ، وبعدها بندمجها مع الـ Prompt عشان الـ LLM يقدر يجاوب بناءً على المعلومات المتاحة.

**Retrieve First → Augment the Prompt → Generate the Answer.**

## **ربط الحلقة بمشروع StockSavvy**

فيه نقطة مهمة جدًا تستحق الوقوف عندها: اللي المحاضر بناه هنا هو الأساس اللي هتحتاجه في RAG Foundation داخل StockSavvy.

**Mapping: Episode → StockSavvy**

|الحلقة|StockSavvy|
|---|---|
|TextReader|Tika Document Extraction|
|TextSplitter|SectionChunker / RecordChunker|
|EmbeddingClient|Embedding Model Integration|
|SimpleVectorStore|PostgreSQL + pgvector|
|JSON Persistence|Tenant-aware database persistence|
|Similarity Search|Tenant-scoped retrieval|
|PromptTemplate|RAG Prompt Construction|
|ChatClient|Spring AI ChatClient|

نفس الفكرة الأساسية

**الفرق:** StockSavvy بيضيف Tenant Isolation وDocument Lifecycle وMetadata وAuditability، ودي اعتبارات مهمة جدًا في تطبيق SaaS حقيقي.

## **أهم حاجة عايزك تفهمها قبل الحلقة اللي بعدها**

متخلطش بين الثلاث عمليات دول:

1. **Embedding:** تحويل النص إلى Vector.
    
2. **Retrieval:** البحث عن الـ Documents المرتبطة بالسؤال.
    
3. **Generation:** استخدام الـ LLM لتوليد الإجابة.
    

كل واحدة ليها مسؤولية مختلفة، وفهم الفصل بينهم هو أساس فهم أي RAG Architecture.

المصدر: الحلقة المرفقة، خصوصًا شرح الـ Vector Databases والـ Embeddings والـ Similarity Search وتنفيذ التطبيق من الدقيقة 2:29 إلى 29:17.

Pasted text(20261214-105636).txt