

الموضوع الأساسي اللي الحلقة بتشرحه هو:

# **Spring AI Output Parsers**

**Topic Name:** LLM Response Parsing & Structured Output

الفكرة إننا بدل ما نستقبل من الـ LLM مجرد `String`، نحول الـ Response إلى Data Structure نقدر نتعامل معاها داخل Java Application بشكل طبيعي.

خلينا نمشي مع الحلقة بالترتيب ونفهم كل جزء وليه بنستخدمه.

# **1. المشكلة الأساسية: Raw LLM Response**

خلينا نفترض إننا بنبعت Prompt للـ LLM:

```
Give me the top 5 songs for Taylor Swift.
```

الـ LLM ممكن يرجع:

```
1. Love Story
2. Blank Space
3. Anti-Hero
4. Shake It Off
5. Cruel Summer
```

المشكلة هنا إن الـ Response عبارة عن:

```
String response;
```

حتى لو طلبت من الـ LLM يرجع JSON، فهو في النهاية بيرجعلك JSON Text داخل String.

مثلاً:

```
{
  "name": "Taylor Swift",
  "songs": ["Love Story", "Blank Space"]
}
```

ده بالنسبة لـ Java مجرد String، مش Java Object.

يعني مش هتقدر تعمل:

```
response.getSongs();
```

لأن `response` مش Object عنده `getSongs()`.

**إذن المشكلة:**

إزاي نحول الـ Raw Response اللي جاي من الـ LLM إلى Java Data Structures نقدر نستخدمها في التطبيق؟

هنا بيظهر دور الـ Output Parsers.

# **2. What is OutputParser?**

الـ `OutputParser` هو Interface في Spring AI مسؤول عن تحويل النص اللي رجع من الـ LLM إلى نوع بيانات محدد.

بشكل مبسط:

**LLM Response**

Raw String / JSON Text

**OutputParser**

Parse & Convert

**List**

List of values

**Map**

Key / Value

**Bean**

Java Object

الحلقة بتشرح 3 Implementations:

1. `ListOutputParser`
    
2. `MapOutputParser`
    
3. `BeanOutputParser`
    

خلينا نفهم كل واحد.

# **3. ListOutputParser**

First Implementation

**إمتى أستخدمه؟**

لما أكون عايز الـ LLM يرجعلي List من العناصر، وكل عنصر عبارة عن قيمة بسيطة.

مثلاً عايز أسماء المنتجات اللي محتاجة Reordering.

الـ Prompt:

```
Give me a list of the top 5 programming languages.
```

بدل ما يرجعلي String بالشكل ده:

```
Java, Python, JavaScript, Go, Rust
```

أنا عايزه يرجع: 

```
List<String>
```

**إزاي نستخدمه؟**

أول حاجة بنعمل Instance من الـ Parser:

```java
ListOutputParser outputParser =
    new ListOutputParser(new DefaultConversionService());
```

خلينا نفهم الجزئية دي.

**ما هو DefaultConversionService؟**

ده Component من Spring Framework مسؤول عن تحويل البيانات من Type إلى Type آخر.

مثلاً تحويل String إلى Integer أو أنواع تانية مدعومة.

الـ ListOutputParser بيستخدمه في تحويل العناصر إلى الـ Target Types المطلوبة.

### **الخطوة الثانية: getFormat()**

```
String format = outputParser.getFormat();
```

ودي نقطة مهمة جدًا.

الـ `getFormat()` بترجعلك تعليمات بتوضح للـ LLM شكل الـ Response المطلوب.

في حالة ListOutputParser، بيطلب منه يرجع القيم بالشكل:

```
foo, bar, baz
```

يعني Comma-Separated Values.

### **الخطوة الثالثة: PromptTemplate**

الحلقة بتستخدم `PromptTemplate` عشان تحط الـ Format Instructions داخل الـ Prompt.

مثلاً:

```java
String message = """
    Give me the top 10 songs for {artist}.

    {format}
    """;
```

وبعدين:

```java
PromptTemplate promptTemplate =
    new PromptTemplate(message);

Prompt prompt = promptTemplate.create(
    Map.of(
        "artist", artist,
        "format", outputParser.getFormat()
    )
);
```

هنا عندنا متغيرين:

- `artist`: اسم الفنان اللي المستخدم طلبه.
    
- `format`: التعليمات اللي الـ Parser عايز الـ LLM يلتزم بيها.
    

### **الخطوة الرابعة: Call & Parse**

```java
Generation generation = chatClient.call(prompt);

List<String> songs = outputParser.parse(
    generation.getOutput().getContent()
);
```

لاحظ الفرق:

قبل استخدام الـ Parser:

```
String response;
```

بعد استخدامه:

```
List<String> songs;
```

دلوقتي تقدر تتعامل مع النتيجة كـ Java List عادية.

**الخلاصة:** استخدم `ListOutputParser` لما تكون محتاج Collection من القيم البسيطة.

# **4. MapOutputParser**

Second Implementation

طيب، ماذا لو أنا مش عايز List بسيطة؟

أنا عايز بيانات مرتبطة ببعضها عن طريق Keys وValues.

مثلاً في الحلقة، الـ Developer عايز Social Media Links لمؤلف معين.

الـ Prompt بيطلب:

```java
Generate a list of social network links
for the author.

Include the author's name as the key
and the social network links as the object.
```

يعني متوقع Response بالشكل ده:

```js
{
  "Craig Walls": {
    "GitHub": "https://github.com/...",
    "LinkedIn": "https://linkedin.com/...",
    "Twitter": "https://twitter.com/..."
  }
}
```

بدل ما أرجع String، عايز:

```
Map<String, Object>
```

### **إزاي نستخدمه؟**

أولاً:

```
MapOutputParser outputParser =
    new MapOutputParser();
```

ثانياً نجيب الـ Format:

```
String format = outputParser.getFormat();
```

ثالثاً نجهز الـ Prompt:

```
String message = """
    Generate social media links for {author}.

    {format}
    """;

PromptTemplate promptTemplate =
    new PromptTemplate(message);

Prompt prompt = promptTemplate.create(
    Map.of(
        "author", author,
        "format", format
    )
);
```

رابعاً نعمل Call ونستخدم الـ Parser:

```
Generation generation = chatClient.call(prompt);

Map<String, Object> result = outputParser.parse(
    generation.getOutput().getContent()
);
```

دلوقتي عندي Map أقدر أتعامل معاها باستخدام:

```
result.get("Craig Walls");
```

**إيه الفرق بين List وMap؟**

|List|Map|
|---|---|
|مجموعة عناصر|Key / Value|
|الوصول بالـ Index|الوصول بالـ Key|
|`List<String>`|`Map<String, Object>`|

مثال:

```java
List<String> songs;
```

مقابل:

```
Map<String, Object> authorInfo;
```

**ملحوظة:** استخدام `Object` هنا بيدينا مرونة، لكن بيقلل Type Safety، لأنك مش عارف نوع كل Value بشكل واضح وقت الـ Compile Time.

وده بياخدنا للـ Implementation الثالثة.

# **5. BeanOutputParser**

Third Implementation

وده أهم واحد في رأيي من ناحية استخدامه في Real-world Applications.

**المشكلة:**

تخيل إن عندك Application بتتعامل مع Authors وBooks.

أنت مش عايز String، ومش عايز Map عامة.

أنت عايز Java Object محدد عندك في المشروع.

مثلاً:

```
public record Author(
    String name,
    List<String> books
) {}
```

هنا أنا عرّفت الـ Structure اللي متوقع أستقبلها.

- `name`: اسم المؤلف.
    
- `books`: قائمة الكتب الخاصة بيه.
    

### **الخطوة الأولى: إنشاء BeanOutputParser**

```
BeanOutputParser<Author> outputParser =
    new BeanOutputParser<>(Author.class);
```

خد بالك من:

```
Author.class
```

أنا هنا بقول للـ Parser:

عايزك تحول الـ Response اللي جاي من الـ LLM إلى Object من النوع `Author`.

الـ Parser بيستخدم الـ Class دي عشان يعرف الـ Structure المطلوب.

### **الخطوة الثانية: getFormat()**

```
String format = outputParser.getFormat();
```

هنا الـ Parser بيجهز Format Instructions مناسبة للـ Java Type اللي أنت حددته.

يعني بدل ما أشرح للـ LLM شكل البيانات بنفسي، الـ Parser بيساعدني أجهز التعليمات المطلوبة.

### **الخطوة الثالثة: تجهيز الـ Prompt**

```
String message = """
    Generate a list of books written by {author}.

    Only include books you are confident
    belong to this author.

    {format}
    """;

PromptTemplate promptTemplate =
    new PromptTemplate(message);

Prompt prompt = promptTemplate.create(
    Map.of(
        "author", author,
        "format", outputParser.getFormat()
    )
);
```

لاحظ إننا أضفنا شرط:

```
Only include books you are confident
belong to this author.
```

ليه؟

لأن الـ LLM ممكن يرجع معلومات غير دقيقة أو ينسب كتب لمؤلف مش بتاعه.

فالـ Developer بيحاول يقلل احتمالية المشكلة دي عن طريق تحسين الـ Prompt.

### **الخطوة الرابعة: Call & Parse**

```
Generation generation = chatClient.call(prompt);

Author result = outputParser.parse(
    generation.getOutput().getContent()
);
```

بص على النتيجة:

**LLM Raw Response**

JSON Text

```
{
  "name": "Ken Kousen",
  "books": [
    "Modern Java Recipes",
    "Making Java Groovy",
    "Gradle for Android"
  ]
}
```

**BeanOutputParser**

**Java Object**

```
Author author = new Author(
    "Ken Kousen",
    List.of(
        "Modern Java Recipes",
        "Making Java Groovy",
        "Gradle for Android"
    )
);
```

Strongly typed result

دلوقتي تقدر تستخدم:

```
author.name();
author.books();
```

وده بيسهل جدًا دمج الـ LLM مع باقي طبقات الـ Application.

# **6. مقارنة الـ Three Output Parsers**

دي أهم مقارنة تحفظها وتفهمها من الحلقة:

|Parser|Return Type|الاستخدام|
|---|---|---|
|ListOutputParser|`List<T>`|قائمة عناصر|
|MapOutputParser|`Map<String,Object>`|Key / Value|
|BeanOutputParser|Custom Java Type|Java Object محدد|

مثال سريع:

```
// List
List<String> skills;

// Map
Map<String, Object> authorInfo;

// Bean
Author author;
```

# **7. إيه اللي بيحصل تحت الغطاء؟**

عايزك تفهم نقطة مهمة جدًا.

الـ OutputParser مش هو المسؤول عن جعل الـ LLM ينتج البيانات بالشكل المطلوب.

فيه عمليتين منفصلتين:

**أولاً: Formatting Instructions**

```
outputParser.getFormat();
```

دي بتساعدنا نوجه الـ LLM عشان يرجع البيانات بالـ Format المطلوب.

**ثانياً: Parsing**

```
outputParser.parse(response);
```

دي بتاخد الـ Response اللي رجع بالفعل وتحوله إلى Java Type.

يعني:

- `getFormat()` → بيساعد في توجيه الـ LLM.
    
- `parse()` → بيحول الـ Response إلى Data Structure.
    

ودي نقطة مهمة جدًا.

لأن الـ LLM مش مضمون يلتزم بالتعليمات بنسبة 100%، وممكن يرجع Invalid Response، وبالتالي عملية الـ Parsing ممكن تفشل.

**إذن OutputParser مش ضمان لصحة البيانات أو لصحة المعلومات اللي رجعها الـ LLM.**

لازم تفضل عامل Validation وError Handling.

# **8. تطبيق المفهوم على StockSavvy**

خلينا ننقل الموضوع لمشروعنا بدل ما يفضل مجرد Demo عن Songs وBooks.

تخيل إن عندنا AI Agent مسؤول عن تحليل المخزون واقتراح Reordering.

عايزين نطلب منه:

```
Analyze this product inventory
and suggest a reorder strategy.
```

والنتيجة المطلوبة:

```
public record ReorderRecommendation(
    Long productId,
    int suggestedQuantity,
    String reason,
    String priority
) {}
```

ممكن نستخدم:

```
BeanOutputParser<ReorderRecommendation> parser =
    new BeanOutputParser<>(
        ReorderRecommendation.class
    );
```

ونضيف Format Instructions للـ Prompt.

بعد استلام الـ Response:

```
ReorderRecommendation recommendation =
    parser.parse(response);
```

دلوقتي عندنا Java Object نقدر نمرره للـ Business Logic.

مثلاً:

```
if (recommendation.priority().equals("HIGH")) {
    // Create an approval request
}
```

لكن خلي بالك من نقطة Architecture مهمة:

**مينفعش تثق في الـ LLM وتنفذ الـ Reordering مباشرة لمجرد إن الـ Parsing نجح.**

لازم تعمل:

1. Validate الـ `productId`.
    
2. التأكد إن المنتج موجود داخل الـ Tenant الحالي.
    
3. Validate الكمية المقترحة والـ Business Rules.
    
4. إنشاء Approval Request للـ Manager.
    
5. تنفيذ العملية بعد الموافقة.
    

وده بالضبط المكان اللي الـ OutputParser بيساعدنا فيه: تحويل AI Output إلى Data نقدر نمررها بأمان خلال الـ Application Layers، مع استمرار تطبيق الـ Business Rules.

# **9. نقطة مهمة: OutputParser vs Structured Output**

محتاج تفرق بين المصطلحين دول.

**OutputParser:**

آلية بتحول الـ LLM Response إلى Java Types، وممكن توفر Format Instructions لتوجيه شكل الاستجابة.

**Structured Output:**

مفهوم أوسع، هدفه إن الـ LLM يرجع بيانات منظمة بدل Free-form Text.

ممكن يتحقق باستخدام Output Parsers، أو باستخدام قدرات Structured Outputs / JSON Schema اللي بيوفرها بعض الـ Model Providers.

يعني مش كل Structured Output لازم يعتمد على نفس الـ Parsing Mechanism.

# **10. Obsidian Notes**

ده الاسم والترتيب اللي أنصحك تسجل بيه التوبيك:

**Spring AI – Output Parsers**

Study Notes

Core concepts and implementations

- **Raw LLM Response:** LLM returns text (`String`), even when the content is JSON.
    
- **OutputParser:** Converts raw LLM responses into Java data structures.
    
- **ListOutputParser:** Parses comma-separated values into `List`.
    
- **MapOutputParser:** Parses structured key-value data into `Map`.
    
- **BeanOutputParser:** Maps the LLM response into a specific Java class or record.
    
- **getFormat():** Generates formatting instructions for the LLM.
    
- **parse():** Converts the returned text into the required Java type.
    
- **PromptTemplate:** Injects dynamic variables and formatting instructions into prompts.
    
- **DefaultConversionService:** Supports type conversion used by the List parser.
    
- **Validation & Error Handling:** Parsing success doesn't guarantee semantic correctness.
    
- **Structured Output:** Broader concept of generating structured LLM responses.
    

# **11. اختبر فهمك – Interview Questions**

خلينا نتأكد إنك فهمت الفكرة مش مجرد حفظت أسماء الـ Classes.

**Spring AI Quiz**

0/4 answered

**Q****1****.** **لو محتاج من الـ LLM يرجع List من أسماء المنتجات، تختار إيه؟**

MapOutputParser

ListOutputParser

BeanOutputParser

**Q****2****.** **إيه الفرق الأساسي بين getFormat() و parse()؟**

الاتنين بيحولوا String إلى Object

getFormat يجهز تعليمات التنسيق وparse يحول الـ Response

parse بيبعت Request للـ LLM

**Q****3****.** **هل نجاح BeanOutputParser في تحويل Response إلى Java Object معناه إن البيانات صحيحة؟**

نعم، الـ Parser بيضمن صحة البيانات

لا، لازم Validation إضافي

نعم، لو الـ Response JSON

**Q****4****.** **ليه BeanOutputParser مناسب أكتر لما يكون عندك DTO أو Record محدد؟**

لأنه بيرجع Object من النوع المحدد

لأنه بيمنع Hallucination تماماً

لأنه بيغني عن Database

Submit answers

**رأيي في الحلقة:** أهم حاجة تخرج بيها مش إنك تحفظ 3 Classes، لكن تفهم إن فيه فرق بين إنك تتواصل مع LLM وتستقبل Text، وبين إنك تدمج الـ LLM داخل Java Application وتخلي مخرجاته جزء من الـ Business Workflow.

وده من الأساسيات اللي هتحتاجها قبل التعمق في AI Agents وRAG في StockSavvy.