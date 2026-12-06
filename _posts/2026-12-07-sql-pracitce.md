---
title: "SQL 문제풀이 #16 - JOIN,GROUP BY"
date: 2026-12-07
categories: [Data,SQL 문제풀이]
tags: [SQL, 프로그래머스]
---

### 65. 카테고리 별 도서 판매량 집계하기 (Lv.3)

---

### 🏷️ **주제**
- GROUP BY, JOIN

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/144855

### 💡 **Point**
- GROUP BY, JOIN

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    BK.CATEGORY,
    SUM(BKS.SALES) AS TOTAL_SALES
FROM BOOK AS BK 
JOIN BOOK_SALES AS BKS
    ON BK.BOOK_ID = BKS.BOOK_ID
WHERE BKS.SALES_DATE >= '2022-01-01' AND BKS.SALES_DATE < '2022-02-01'
GROUP BY BK.CATEGORY
ORDER BY BK.CATEGORY ASC;

```

### 📝 오답노트
- 날짜는 작은따옴표('') 붙이기



<br>

---

<br>

### 66. 조건에 맞는 사용자와 총 거래금액 조회하기 (Lv.3)

---

### 🏷️ **주제**
- JOIN, GROPUP BY, HAVING

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/164668

### 💡 **Point**
- JOIN, GROPUP BY, HAVING

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    UGU.USER_ID,
    UGU.NICKNAME,
    SUM(UGB.PRICE) AS TOTAL_SALES
FROM USED_GOODS_BOARD AS UGB
JOIN USED_GOODS_USER AS UGU
    ON UGB.WRITER_ID = UGU.USER_ID
WHERE UGB.STATUS = 'DONE' 
GROUP BY UGU.USER_ID
HAVING SUM(UGB.PRICE) >= 700000
ORDER BY TOTAL_SALES ASC ;
```

### 📝 오답노트
- WHERE, HAVING.
- 조건이 한 건에 걸리면 WHERE, 조건이 집계(합계 등)에 걸리면 GROUP BY

<br>

---

<br>



### 67. 조건별로 분류하여 주문상태 출력하기 (Lv.3)

---

### 🏷️ **주제**
-  SELECT

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/131113

### 💡 **Point**
-  SELECT

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    ORDER_ID,
    PRODUCT_ID,
    OUT_DATE,
    CASE 
        WHEN OUT_DATE < '2022-05-02' THEN '출고완료'
        WHEN OUT_DATE IS NULL THEN '출고미정'
        ELSE '출고대기'
    END AS 출고여부
FROM FOOD_ORDER
ORDER BY ORDER_ID ASC;

```

### 📝 오답노트
- CASE WHEN 활용
- CASE 컬럼 WHEN - 값이 같은 지 비교
- CASE WHEN 조건 - <,>,IS NULL 등 조건 비교


<br>

---

<br>

