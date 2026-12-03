---
title: "SQL 문제풀이 #13 - JOIN,GROUP BY"
date: 2026-12-03
categories: [Data,SQL 문제풀이]
tags: [SQL, 프로그래머스]
---

### 44. 자동차 종류 별 특정 옵션이 포함된 자동차 수 구하기 (Lv.2)

---

### 🏷️ **주제**
- GORUP BY

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/151137

### 💡 **Point**
- GROUP BY 

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    CAR_TYPE,
    COUNT(CAR_ID) AS CARS
FROM CAR_RENTAL_COMPANY_CAR
WHERE OPTIONS LIKE '%통풍시트%' OR  OPTIONS LIKE '%열선시트%' OR  OPTIONS LIKE '%가죽시트%'
GROUP BY CAR_TYPE
ORDER BY CAR_TYPE  ASC;


```

### 📝 오답노트
- ','(콤마)로 여러 값이 들어가는 값은 IN 이 아닌 LIKE 활용

<br>

---

<br>

### 45. 조건에 맞는 도서와 저자 리스트 출력하기 (Lv.2)

---

### 🏷️ **주제**
- JOIN

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/144854

### 💡 **Point**
- JOIN

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    B.BOOK_ID,
    A.AUTHOR_NAME,
    B.PUBLISHED_DATE
FROM BOOK AS B
JOIN AUTHOR AS A 
    ON B.AUTHOR_ID = A.AUTHOR_ID
WHERE CATEGORY IN ('경제')
ORDER BY B.PUBLISHED_DATE ASC;

```


<br>

---

<br>



### 46. 성분으로 구분한 아이스크림 총 주문량 (Lv.2)

---

### 🏷️ **주제**
-  JOIN, GROUP BY

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/133026

### 💡 **Point**
- JOIN, GROUP BY

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    I.INGREDIENT_TYPE,
    SUM(F.TOTAL_ORDER) AS TOTAL_ORDER
FROM FIRST_HALF AS F
JOIN ICECREAM_INFO AS I
    ON F.FLAVOR = I.FLAVOR
GROUP BY I.INGREDIENT_TYPE
ORDER BY TOTAL_ORDER ASC; 

```

### 📝 오답노트
- GROUP BY 및 JOIN 활용
- SQL 데이터 읽는 순서 : FROM -> JOIN ON -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> LIMIT

<br>

---

<br>


