list => ordered ,allow repeate ,can access element with index 
List<String> names = new ArrayList<String>();
Set doesnot support repeatnece
set<String> name = new HashSet<>();
Map<Long,Product> products = new HashMap();

List<String> names = List.of("ali","robaa","yasser")

Read -> split into chunks -> embed + store 

![[Pasted image 20261210001452.png]]

Document ingestion -> Embed Chunks ->store in vector db ->retrieve chunks -> LLM Context window -> accurate answer 

Retrieval : نبحث في ال knowledge base عن المعلومات الاكثر ارتباطا بالسؤال 
Augmented : 
Generation : نبعت السؤال مع المعلومات لل llm وهو يصيغ الاجابه اعتماادا عليها 

User Question:
What was the last price of SKU-100?

        |
        v

   Query Embedding
        |
        v

   Vector Search
        |
        v

 Retrieve Relevant Chunks
        |
        v

   Context + Question
        |
        v

       LLM
        |
        v

 Grounded Answer + Sources

Apache Tika -> java Library to extract text from files.


an extension from postgress that we use instead of a vector db and it allows us to use similarity search inside postgres and it add vector datatype 
CREATE EXTENSION IF NOT EXISTS vector ;


text                 -------Embedding----->    vector 
ال texts اللي ليها معاني متقاربه بيطلعلها vectors قريبه من بعض 


1. المستخدم يسأل: "إيه مدة الضمان؟"
2. تبعت السؤال لنفس الـ embedding model → يرجع vector.
3. تدوّر في pgvector على أقرب chunks للـ vector ده (cosine similarity).
4. تاخد أقرب 3-5 chunks وتبعتهم مع السؤال للـ LLM يجاوب منهم.

![[Pasted image 20261210131043.png]]
