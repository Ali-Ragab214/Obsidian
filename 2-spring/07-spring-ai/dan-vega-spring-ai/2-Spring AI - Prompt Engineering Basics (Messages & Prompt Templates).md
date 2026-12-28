هنا عندنا Topic أساسي اسمه:


## **1. Creating Prompts Programmatically**

في Spring AI، الـ `Prompt` هو الـ Object اللي بيجمع الـ Messages اللي هنبعتها للـ LLM.

عندنا أنواع Messages، أهمها:

- `SystemMessage`: بيحدد دور الـ LLM والـ Instructions اللي لازم يلتزم بيها.
    
- `UserMessage`: بيمثل السؤال أو الطلب اللي جاي من المستخدم.
    

**Example:**

```java
public String joke() {

    var system = new SystemMessage(
        "Your primary function is to tell jokes. If someone asks for something else, only tell jokes."
    );

    var user = new UserMessage("Tell me a joke about cats");

    Prompt prompt = new Prompt(List.of(system, user));

    return chatClient.call(prompt)
            .getResult()
            .getOutput()
            .getContent();
}
```

**اللي بيحصل هنا:**

1. بنحدد الـ Behavior بتاع الـ LLM باستخدام `SystemMessage`.
    
2. بنحدد طلب المستخدم باستخدام `UserMessage`.
    
3. بنجمع الـ Messages في `Prompt`.
    
4. بنبعت الـ Prompt للـ LLM عن طريق `ChatClient`.
    
5. بنستخرج الـ Response باستخدام `getOutput().getContent()`.
    

## **2. Prompt Template**

بدل ما نكتب الـ Prompt يدويًا كل مرة، ممكن نستخدم `PromptTemplate` عشان نعمل Reusable Prompts ونستخدم Variables تتغير حسب الـ User Input.

يعني بدل ما نكتب Prompt ثابت، بنعمل Template فيه Placeholders ونبعتله القيم وقت التشغيل.

### **Step 1 — Create Prompt Template File**

داخل `resources` بنعمل Folder اسمه `prompts`، وجواه ملف مثلًا `youtube.st`.

**resources**

**prompts**

**youtube.st**

داخل الملف بنكتب الـ Template:

```
Suggest the most popular YouTube channels
in the following genre: {genre}.

Return the results in a clear format.
```

هنا `{genre}` عبارة عن Placeholder هنعوضه بقيمة وقت التشغيل.

### **Step 2 — Load the Template**

بنستخدم `@Value` عشان نقرأ الملف من الـ Classpath:

```
@Value("classpath:/prompts/youtube.st")
private Resource ytPromptResource;
```

- `Resource`: بيمثل الملف اللي موجود داخل الـ Resources.
    
- `@Value`: بتعمل Inject للـ Resource داخل الـ Class.
    

### **Step 3 — Create Prompt Dynamically**

```java
PromptTemplate promptTemplate =
        new PromptTemplate(ytPromptResource);

Prompt prompt = promptTemplate.create(
        Map.of("genre", genre)
);
```

هنا:

- `PromptTemplate`: بيقرأ الـ Template.
    
- `create()`: بتعمل Replace للـ Placeholders بالقيم اللي بعتها.
    
- `Map.of()`: بتبعت اسم الـ Variable والقيمة بتاعته.
    

مثلاً لو `genre = "Technology"`، هيتم استبدال `{genre}` بـ `Technology`.

### **Step 4 — Send Prompt to LLM**

```java
return chatClient.call(prompt)
        .getResult()
        .getOutput()
        .getContent();
```

بنرسل الـ Prompt بعد ما جهزناه للـ LLM ونستخرج النتيجة.

## **3. Why PromptTemplate?**

استخدام `PromptTemplate` بيدينا شوية مميزات:

1. **Reusability:** نستخدم نفس الـ Prompt مع Inputs مختلفة.
    
2. **Separation of Concerns:** نفصل الـ Prompts عن Java Code.
    
3. **Maintainability:** نقدر نعدل الـ Prompt من غير ما نغير الـ Java Code.
    
4. **Dynamic Prompts:** نقدر نمرر Variables مختلفة حسب طلب المستخدم.
    

## **Interview Quick Revision**

|Concept|Responsibility|
|---|---|
|`SystemMessage`|Defines LLM behavior|
|`UserMessage`|Contains user's request|
|`Prompt`|Groups messages together|
|`PromptTemplate`|Creates dynamic prompts using variables|
|`Resource`|Loads the template file|
|`Map.of()`|Supplies placeholder values|

Important

**الفرق الأساسي:**

- `Prompt`: بنعمله مباشرة من Messages.
    
- `PromptTemplate`: بنستخدمه لما نحتاج Template قابلة لإعادة الاستخدام وفيها Dynamic Variables.
    

**اسم التوبيك المقترح في Obsidian:**

`Spring AI - Prompt Engineering Basics (Messages & Prompt Templates)`