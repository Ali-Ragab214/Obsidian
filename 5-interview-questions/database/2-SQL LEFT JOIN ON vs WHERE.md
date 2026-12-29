### Tags
![[Pasted image 20261229232041.png]]

![[Pasted image 20261229232447.png]]
![[Pasted image 20261229232456.png]]
```sql
SELECT c.customer_id, c.customer_name, o.order_id  
FROM customers c  
LEFT JOIN orders o  
ON c.customer_id = o.customer_id  
AND o.status = 'completed';  
```

دي كدا ب ON هتجيب كل ال RECORDS وهتطبق ال LEFT JOIN والريكورد اللي ملوش status هتخليها ب  null وترجعها 

لكن ب where زي ما في ال سؤال where clause هتلغي ال Left Join وتحوله ل inner join وتجيب بس اللي حالتهم complete

sql, joins, interview

### Created

2026-12-29

# SQL LEFT JOIN: الفرق بين ON و WHERE

> [!summary] الخلاصة
> 
> - **`ON`**: كل العملاء، ومعاهم الـ orders المكتملة بس، واللي معندوش ياخد `NULL`.
> - **`WHERE`**: العملاء اللي عندهم order مكتمل بس.

## البيانات

### customers

|customer_id|customer_name|
|---|---|
|1|أحمد|
|2|منى|
|3|كريم|
|4|سارة|
|5|يوسف|

### orders

|order_id|customer_id|status|
|---|---|---|
|101|1|completed|
|102|1|completed|
|103|2|cancelled|
|104|3|pending|
|105|3|completed|
|106|4|completed|

## الشرط في WHERE

sql

```sql
SELECT c.customer_id, c.customer_name, o.order_id
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.status = 'completed';
```

|customer_id|customer_name|order_id|
|---|---|---|
|1|أحمد|101|
|1|أحمد|102|
|3|كريم|105|
|4|سارة|106|

`WHERE` بتفلتر بعد الـ join، فمنى ويوسف بيتشالوا. النتيجة هنا زي `INNER JOIN`.

## الشرط في ON

sql

```sql
SELECT c.customer_id, c.customer_name, o.order_id
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
                  AND o.status = 'completed';
```

|customer_id|customer_name|order_id|
|---|---|---|
|1|أحمد|101|
|1|أحمد|102|
|2|منى|NULL|
|3|كريم|105|
|4|سارة|106|
|5|يوسف|NULL|

`ON` بتحدد أنهي orders تتربط بالعميل، من غير ما تشيل أي عميل.

> [!note] خلي بالك
> 
> - `NULL` هنا معناها إن مفيش order مطابق للشرط، مش إن الـ order ملوش status.
> - أحمد ظاهر مرتين لأن عنده orderين مكتملين.

> [!tip] القاعدة في الـ `LEFT JOIN`، شرط الجدول اليمين مكانه غالبًا في `ON`.