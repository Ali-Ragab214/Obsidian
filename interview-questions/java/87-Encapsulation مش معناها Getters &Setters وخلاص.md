


دي نقطة مهمة في الانترفيو.

Encapsulation معناها إنك:

> ==**تجمع الـ state والbehavior المرتبطين ببعض داخل object، وتتحكم في الوصول للـ internal state.**==

يعني بدل:

```java
account.balance = -100;
```

تخلي الـ object هو اللي يتحكم:

```java
account.withdraw(100);
```

وهو يقرر هل العملية valid ولا لأ.




بص Encapsulation يعني اننا بنجمع ال  data وال method اللي بنتعامل معاها داخل نفس ال class ونحمي ال internal state من ال invalid input  يعني مثلا حد يخلي ال رصيد بالسالب او العمر وهكذا 
مش مجرد اخفاء لل fields كمان بنتحكم في ازاي ال object بيتغير ونضمن ان التغييرات دي تحافظ علي ال business rules