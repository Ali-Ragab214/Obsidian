
- Definition.
    
- Core Concepts.
    
- Practical Examples.
    
- Spring Boot Examples.
    
- Common Interview Questions.
    
- Important Notes & Best Practices.
    

وهنمشي من الأساسيات لحد الـ Advanced Design، بحيث في النهاية تكون فاهم إزاي تصمم API احترافية، وتقدر تناقش أي قرار تصميمي في Interview.

## **أولًا: أحطه تحت Backend Topics؟**

أيوه، وده التنظيم اللي أرشحه:

**Backend Engineering**

**API Development & Design**

REST API Design

HTTP Protocol & Methods

API Versioning

API Documentation (OpenAPI / Swagger)

API Security

ممكن بعد كده نفصل كل Topic في Note مستقلة ونربطهم ببعض باستخدام Obsidian Links.

# **REST API Design — Complete Interview Notes**

Part 1 — Fundamentals
Backend Engineering

## **1. What is REST API?**

### **1.1 First, What is an API?**

**API (Application Programming Interface)** هي وسيلة بتسمح لبرنامج يتواصل مع برنامج تاني من خلال Interface متفق عليها.

مثال:

عندنا تطبيق E-commerce:

- Frontend: React.
    
- Backend: Spring Boot.
    
- Database: PostgreSQL.
    

الـ Frontend محتاج يعرض المنتجات، فيبعت Request للـ Backend.

الـ Backend يستقبل الطلب، يتعامل مع الـ Database، ويرجع Response للـ Frontend.
![[Pasted image 20261229144851.png]]



الـ API هنا هي الـ Contract أو الواجهة اللي الطرفين بيتواصلوا من خلالها.

### **1.2 What is REST?**

**REST = Representational State Transfer**

REST هو Architectural Style قدمه Roy Fielding في أطروحته للدكتوراه سنة 2000.

بمعنى أبسط:

هو مجموعة من المبادئ والقيود (Architectural Constraints) اللي بنستخدمها لتصميم Distributed Systems، وخصوصًا Web APIs.

خلي بالك من النقطة دي:

- REST مش Programming Language.
    
- REST مش Framework.
    
- REST مش Protocol.
    
- REST مش بديل لـ HTTP.
    
- REST هو Architectural Style، وغالبًا بنستخدم HTTP لتنفيذه.
    

يعني لما نقول REST API، غالبًا بنقصد API مصممة وفق مبادئ REST وبتستخدم HTTP للتواصل.

### **1.3 What is a RESTful API?**

مصطلح RESTful بنستخدمه لوصف API بتلتزم بمبادئ REST.

يعني ال REST  دي مبادئ 

مش أي API بتستخدم HTTP تبقى RESTful!

مثال:

```
POST /getAllProducts
POST /deleteProduct?id=10
POST /updateProduct
```

الـ API دي بتستخدم HTTP، لكن تصميمها مش RESTful بشكل جيد؛ لأنها بتستخدم HTTP كوسيلة لنقل الطلبات فقط، من غير الاستفادة الصحيحة من الـ HTTP Semantics والـ Resource-Oriented Design.

تصميم أفضل:

```
GET    /products
GET    /products/10
POST   /products
PUT    /products/10
DELETE /products/10
```

هنفهم ليه التصميم التاني أفضل بالتفصيل لما نوصل لـ HTTP Methods وResource Naming.

## **2. REST Architectural Constraints**

دي من أهم أجزاء REST، وممكن جدًا تتسأل في Interview:

**What are the six architectural constraints of REST?**

six architectural constraints of REST =>

REST بيعتمد على 6 Constraints:

### **2.1 Client-Server Architecture**

الـ Client والـ Server بيكونوا منفصلين عن بعض، وكل واحد ليه مسؤولية مستقلة.

- Client: مسؤول عن User Interface وتجربة المستخدم.
    
- Server: مسؤول عن Business Logic والـ Data Management.
    

مثال:

React Application هو Client، وSpring Boot Application هو Server.

**Why is this important?**

- Separation of Concerns.
    
- Independent Development.
    
- Better Maintainability.
    
- إمكانية تغيير الـ Frontend من React إلى Angular بدون الحاجة لإعادة كتابة الـ Backend.
    

[An In-Depth Guide to Single Page Applications (SPAs) | Relia Software](https://images.openai.com/static-rsc-4/MlJM0MRZJBBfM_emcaMayeRWXqd4xkHvQIuZE6ewFZE6alVl3vh-SK-8TzKA2GR7T5vgYt1eQW4HsC8C68oqtK0purqpk0Zoq3LCcuq0wNNnyXvEQJ1yeimySpZ_ECu9a69w7BWa48drfeG-UCrCCsmRf1ayaZKgpfcPgXMxfyI?purpose=inline)
[reliasoftware.com](https://reliasoftware.com/blog/single-page-applications-spas?utm_source=chatgpt.com)

### **2.2 Statelessness**


دي من أهم المبادئ، وركز فيها كويس.

==🔵معنى Stateless إن الـ Server مش بيحتفظ بـ Client Session State بين الـ Requests.==

==🔵كل Request لازم يحتوي على المعلومات المطلوبة عشان الـ Server يقدر يفهمه ويتعامل معاه بشكل مستقل.==

مثال:

عندنا User عمل Login وحصل على JWT.

لما يبعت Request:

```
GET /api/v1/orders
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

الـ Server يقدر يتحقق من هوية المستخدم من الـ Token الموجود في الـ Request.

مش محتاج يعتمد على Session مخزنة في ذاكرته عشان يعرف المستخدم.

**Advantages:**

- Easier Horizontal Scaling.
    
- Better Reliability.
    
- No Server-side Session Dependency.
    
- Easier Load Balancing.
    

**Interview Trap:**

هل Stateless معناها إن الـ Server مبيخزنش أي Data؟

لا!

الـ Server ممكن يخزن:

- ==🔴Users.==
    
- ==🔴Orders.==
    
- ==🔴Products.==
    
- ==🔴Database Records.==
    
- ==🔴Cache Data.==
    

المقصود إنه مش بيحتفظ بـ Client Session State بين الـ Requests كشرط لفهم الطلب التالي.

كمان وجود JWT مش معناه تلقائيًا إن التطبيق Stateless؛ طريقة إدارة الـ Authentication والـ Session هي اللي بتحدد ده.

### **2.3 Cacheability**

الـ Responses لازم تكون قابلة للتحديد إذا كان مسموح تخزينها في Cache ولا لأ.

ليه؟

عشان نقلل Requests المتكررة ونحسن Performance.

مثال:

```
GET /api/v1/products
```

ممكن الـ Server يرجع:

```
HTTP/1.1 200 OK
Cache-Control: public, max-age=3600
```

معنى ده إن الـ Response ممكن يتخزن في Cache لمدة ساعة، وفقًا للـ Cache Policy.

من الـ HTTP Headers المهمة:

|Header|Responsibility|
|---|---|
|Cache-Control|Defines caching rules|
|ETag|Identifies a specific resource representation|
|Last-Modified|Indicates last modification time|
|If-None-Match|Conditional request using ETag|

**Why is it important?**

- Reduce Server Load.
    
- Reduce Network Traffic.
    
- Improve Response Time.
    

ملحوظة: مش كل API Response ينفع تتعملها Cache؛ لازم نراعي خصوصية البيانات وصلاحية الـ Response.

### **2.4 Uniform Interface**

معناها إن التواصل بين الـ Client والـ Server يكون من خلال Interface موحدة ومتوقعة.

وده من أهم مبادئ REST.

بتعتمد على أربع أفكار أساسية:

1. Resource Identification: تحديد الـ Resources باستخدام URIs.
    
2. Resource Manipulation Through Representations: التعامل مع الـ Resources من خلال Representations.
    
3. Self-Descriptive Messages: الـ Messages تحتوي على معلومات كافية لفهم طبيعتها.
    
4. HATEOAS: الـ Responses ممكن تحتوي على Links بتوضح العمليات المتاحة على الـ Resources.
    

هنفصل الأربع نقاط دول في جزء مستقل؛ لأنهم مهمين جدًا.

### **2.5 Layered System**

الـ Client مش لازم يعرف كل التفاصيل الداخلية للـ Server أو عدد الـ Layers الموجودة بينه وبينه.

ممكن الـ Request يمر على:

```
Client
   |
Load Balancer
   |
API Gateway
   |
Authentication Filter
   |
Spring Boot Application
   |
Database
```

الـ Client بيتعامل مع الـ API من غير ما يحتاج يعرف تفاصيل البنية الداخلية.

**Advantages:**

- Better Security.
    
- Scalability.
    
- Separation of Responsibilities.
    
- Easier Infrastructure Management.
    

### **2.6 Code on Demand (Optional)**

ده الـ Constraint الوحيد الاختياري في REST.

معناه إن الـ Server ممكن يبعت Executable Code للـ Client عشان يضيف له Functionality.

مثال تقليدي:

Server يبعت JavaScript للـ Browser والـ Browser ينفذه.

مش شرط كل REST API تطبق المبدأ ده.

## **3. Resource-Oriented Design**

دي نقطة محورية في REST API Design.

### **3.1 What is a Resource?**

الـ Resource هو أي Entity أو Concept بنقدر نحدده ونتعامل معاه من خلال الـ API.

في E-commerce System، عندنا:

- Products.
    
- Users.
    
- Orders.
    
- Categories.
    
- Payments.
    

كل واحد من دول ممكن يكون Resource.

### **3.2 Resource vs Representation**

خلي بالك من الفرق:

**Resource:** الحاجة نفسها اللي بنحددها ونتعامل معاها.

**Representation:** الشكل اللي بنبعت بيه بيانات الـ Resource للـ Client.

مثال:

عندنا Product:

```
{
  "id": 10,
  "name": "Laptop",
  "price": 25000,
  "available": true
}
```

ده JSON Representation للـ Product Resource.

ممكن نفس الـ Resource يتم تمثيله بأشكال مختلفة، مثل JSON أو XML.

يعني الـ Resource مش هو الـ JSON نفسه!

### **3.3 URI — Uniform Resource Identifier**

بنستخدم URI عشان نحدد الـ Resource.

مثال:

```
/products/10
```

ده بيحدد Product معين.

ومثال تاني:

```
/orders/1001
```

ده بيحدد Order معين.

الـ URI بيحدد الـ Resource، والـ HTTP Method بيحدد نوع العملية المطلوبة عليه.

ودي فكرة مهمة جدًا هنرجعلها في تصميم الـ Endpoints.

## **4. REST vs SOAP vs RPC**

سؤال مشهور في الـ Interviews.

|REST|SOAP|RPC|
|---|---|---|
|Architectural Style|Protocol|Communication Pattern|
|Resource-oriented|Operation-oriented|Procedure-oriented|
|Commonly uses JSON|XML-based messaging|Multiple formats|
|Commonly uses HTTP|Can use multiple protocols|Can use HTTP and others|
|Lightweight in common web APIs|More formal standards|Focuses on invoking operations|

مثال:

REST:

```
GET /products/10
```

RPC:

```
POST /getProduct
```

SOAP بيستخدم XML Envelope وبيكون ليه Message Structure محددة.

**Important:** REST مش Protocol، بينما SOAP Protocol. ومتخلطش بين REST وHTTP.

## **5. Common Interview Questions**

**Q1: What is REST?**

REST is an architectural style for designing distributed systems. It defines a set of constraints such as client-server architecture, statelessness, cacheability, uniform interface, layered system, and optional code on demand.

**Q2: Is REST a protocol?**

No. REST is an architectural style, not a communication protocol. HTTP is commonly used to implement RESTful APIs.

**Q3: What is the difference between REST and RESTful?**

REST refers to the architectural style itself, while RESTful describes an API that follows REST architectural constraints.

**Q4: Does using HTTP automatically make an API RESTful?**

No. Using HTTP alone is not sufficient. The API should follow REST principles and architectural constraints.

**Q5: What does Stateless mean in REST?**

Each request must contain enough information to be processed independently. The server should not rely on stored client session state between requests.

**Q6: Does Stateless mean the server cannot use a database?**

No. Statelessness concerns client session state, not application data persistence. The server can still use databases and caches.

**Q7: What are REST's six architectural constraints?**

1. Client-Server.
    
2. Stateless.
    
3. Cacheable.
    
4. Uniform Interface.
    
5. Layered System.
    
6. Code on Demand (Optional).
    

## **6. Study Roadmap — REST API Design**

مش هنقف عند الأساسيات. دي الخريطة اللي هنغطيها بالترتيب:

1. **REST Fundamentals**
    
    Current
    
    REST, Architectural Constraints, Resources, Representations.
    
2. **Resource & URI Design**
    
    Resource Naming, Nouns vs Verbs, Nested Resources, Relationships.
    
3. **HTTP Methods & Semantics**
    
    GET, POST, PUT, PATCH, DELETE, Safe Methods, Idempotency.
    
4. **HTTP Status Codes**
    
    2xx, 3xx, 4xx, 5xx وأهم الحالات في الـ Backend.
    
5. **Request & Response Design**
    
    DTOs, JSON, Headers, Content Negotiation, Validation.
    
6. **Error Handling**
    
    Standard Error Responses, Problem Details (RFC 9457).
    
7. **Pagination, Filtering & Sorting**
    
    Offset Pagination, Cursor Pagination, Query Parameters.
    
8. **API Versioning**
    
    URI Versioning, Header Versioning, Backward Compatibility.
    
9. **Advanced REST Concepts**
    
    HATEOAS, Hypermedia, ETags, Conditional Requests.
    
10. **API Security & Best Practices**
    
    Authentication, Authorization, Rate Limiting, CORS.
    
11. **Practical Spring Boot Implementation**
    
    تطبيق كل المفاهيم على مشروع واقعي.

## **Obsidian Note**

دي أول Note جاهزة تحفظها، ونقدر نربط باقي الأجزاء بيها باستخدام Wikilinks.

---

title: REST API Design — Fundamentals  
tags:

- Backend
    
- API-Development
    
- REST
    
- Interview-Preparation  
    status: Learning
    

---

# REST API Design — Fundamentals

## 1. What is an API?

API (Application Programming Interface) is an interface that allows different software applications to communicate with each other through a defined contract.

Example:

- React Frontend sends an HTTP Request.
    
- Spring Boot Backend processes the request.
    
- Backend communicates with PostgreSQL.
    
- Backend returns an HTTP Response.
    

## 2. What is REST?

REST (Representational State Transfer) is an architectural style introduced by Roy Fielding in 2000.

It defines architectural constraints for designing distributed systems.

**Important:**

- REST is not a programming language.
    
- REST is not a framework.
    
- REST is not a protocol.
    
- REST is an architectural style.
    
- HTTP is commonly used to implement RESTful APIs.
    

## 3. REST vs RESTful

- REST: The architectural style.
    
- RESTful API: An API that follows REST architectural constraints.
    

Using HTTP does not automatically make an API RESTful.

## 4. REST Architectural Constraints

### 4.1 Client-Server

Separates the Client from the Server.

Benefits:

- Separation of Concerns.
    
- Independent Development.
    
- Better Maintainability.
    

### 4.2 Statelessness

Every request must contain enough information to be processed independently.

The server should not depend on stored client session state between requests.

Benefits:

- Horizontal Scalability.
    
- Easier Load Balancing.
    
- Better Reliability.
    

**Interview Note:** Stateless does not mean the server cannot store application data in a database or cache.

### 4.3 Cacheability

Responses should explicitly define whether they can be cached.

Important HTTP Headers:

- Cache-Control
    
- ETag
    
- Last-Modified
    
- If-None-Match
    

Benefits:

- Reduced Network Traffic.
    
- Improved Performance.
    
- Reduced Server Load.
    

### 4.4 Uniform Interface

Provides a consistent way for clients and servers to communicate.

Four principles:

1. Resource Identification.
    
2. Resource Manipulation Through Representations.
    
3. Self-Descriptive Messages.
    
4. HATEOAS.
    

### 4.5 Layered System

The client does not need to know whether it communicates directly with the application or through intermediate components.

Examples:

- Load Balancer.
    
- API Gateway.
    
- Authentication Filters.
    
- Reverse Proxy.
    

### 4.6 Code on Demand (Optional)

The server can optionally transfer executable code to the client.

Example: JavaScript delivered to a browser.

## 5. Resource-Oriented Design

### Resource

A resource is an identifiable entity or concept exposed through an API.

Examples:

- Products.
    
- Users.
    
- Orders.
    
- Payments.
    

### Representation

A representation is the format used to communicate a resource.

Example: JSON or XML.

A resource is not the same as its JSON representation.

## 6. URI

URI (Uniform Resource Identifier) identifies a resource.

Examples:

- `/products`
    
- `/products/10`
    
- `/orders/1001`
    

The URI identifies the resource, while the HTTP Method describes the requested operation.

## 7. REST vs SOAP vs RPC

|REST|SOAP|RPC|
|---|---|---|
|Architectural Style|Protocol|Communication Pattern|
|Resource-oriented|Operation-oriented|Procedure-oriented|
|Commonly JSON|XML messaging|Multiple formats|

## 8. Interview Questions

1. What is REST?
    
2. Is REST a protocol?
    
3. What is the difference between REST and RESTful?
    
4. Does using HTTP automatically make an API RESTful?
    
5. What does Stateless mean?
    
6. Does Stateless mean the server cannot use a database?
    
7. What are the six REST architectural constraints?
    
8. What is the difference between a Resource and a Representation?
    

## 9. Related Notes

- [[HTTP Protocol & Methods]]
    
- [[Resource & URI Design]]
    
- [[HTTP Status Codes]]
    
- [[Request & Response Design]]
    
- [[API Versioning]]
    
- [[OpenAPI & Swagger]]
    
- [[API Security]]

**اقتراحي في المذاكرة:** متحفظش الـ Six Constraints كقائمة بس. افهم كل واحدة، واعرف تشرح ليه موجودة وإيه المشكلة اللي بتحلها.

والخطوة الجاية هنمسك **Resource & URI Design** بالتفصيل، ونعرف إزاي نصمم Endpoints صح، وإمتى نستخدم Nouns وإمتى نستخدم Verbs، وإزاي نتعامل مع العلاقات بين الـ Resources.