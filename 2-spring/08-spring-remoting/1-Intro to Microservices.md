-Applications start small and well structured
-When we need a class we create it, when we need a dependency we import it
-Although multiple people work on the same project, it's easy enough to coordinate and merge
-Issues are easy enough to track and solve between the team
-Building and deploying the code is simple and quick enough so downtime is minimal

==🔴"Monolithic architecture is an architectural style where the entire application is built, packaged, and deployed as a single unit, even if it contains multiple modules or layers."==

![[Pasted image 20261231005051.png]]

# Microservice architecture:
Microservice architecture is a ==🟢design== ==🟢pattern for developing software systems== where the application is broken down into ==🔴small, loosely coupled services==, ==🔵each responsible for a specific business functionality==


1-Independent Services: Each service represents a specific business capability and can be developed, deployed, and scaled independently of other services.

2-Decentralized Data Management: Each microservice typically manages its own database, leading to more modular and autonomous services.

3-Loose Coupling : Microservces co mmunicate through lightweight protocols like (http/Rest , ==🟣message queues==)
وده يعتبر من أهم مبادئ الـ **Microservices Architecture**.

اسم المبدأ ده **Database per Service**.
![[Pasted image 20261231010241.png]]

3-Loose Coupling: Microservices communicate through lightweight protocols (e.g., HTTP/REST, message queues), reducing dependencies between services.


# Benefits
1-Scalability: Services can be scaled independently based on demand, improving resource efficiency. 

2-Resilience: Failure in one service does not necessarily bring down the entire system, leading to improved fault tolerance.

3-Continuous Deployment: Services can be updated and deployed independently, allowing for faster release cycles.

# Challenges 
1-Increased Complexity: Managing multiple services and their interactions adds complexity, particularly in areas like deployment, monitoring, and debugging.

2-Data Consistency: Ensuring consistency across distributed services with separate databases can be challenging.

=> So microservices offer flexibility and scalability, but they require careful management to handle their complexity


# Inter-process communications 
عندنا طريقتين الابليكشنز بيكلموا بعض بيهم 
There are 2 ways for apps to communicate with each others
1-Sync: issue request from the first app to the second app directly and wait reply, using Blocking Restful APIs for example

2-Async: issue the request and return immediately without blocking, using a ==🔴Message broker== for example

في 2 احنا جيبنا component جديد سميناه message broker دا بي hold messages بين ال apps وبعضها بيعملها ==🟠hold== in QUEUE 

ال message broker  دا  وسيط بين ال services ياما يستقبل ال messages من سيرفيز ويوصلها لاخري  ويخزنها في queue ياما يوزعها وبيفصل ال producer عن ال consumer  ويساعد في ال  scalability and reliabilitiy 


# ==🔴WARNING==  
 Yes microservices are cool, but they are not always the ideal choice => 
- Microservices’ architecture is much more complex than that of the monolithic and has much longer initial development phase which might not suit some businesses (small businesses or POCs)

- Transaction management is now much harder too, as there are different components and databases it becomes much more complex to commit or Rollback changed while maintaining ACID (lookup Sagas in microservices)

النقطه التانيه مهمه احنا كدا خسرنا ال ACID 