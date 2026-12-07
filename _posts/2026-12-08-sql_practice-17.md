---
title: "SQL 문제풀이 #17 - JOIN"
date: 2026-12-08
categories: [Data,SQL 문제풀이]
tags: [SQL, 프로그래머스]
---

### 68. 있었는데요 없었습니다 (Lv.3)

---

### 🏷️ **주제**
-  JOIN

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/59043

### 💡 **Point**
- JOIN

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    I.ANIMAL_ID,
    I.NAME
FROM ANIMAL_INS AS I 
JOIN ANIMAL_OUTS AS O 
    ON I.ANIMAL_ID = O.ANIMAL_ID
WHERE I.DATETIME > O.DATETIME
ORDER BY I.DATETIME ASC;

```

### 📝 오답노트
- 날짜 조건 잘 확인해서 작성하기. JOIN



<br>

---

<br>

### 69. 오랜 기간 보호한 동물(1) (Lv.3)

---

### 🏷️ **주제**
- JOIN, 서브쿼리

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/59044

### 💡 **Point**
- JOIN, 서브쿼리

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    NAME,
    DATETIME
FROM ANIMAL_INS
WHERE ANIMAL_ID NOT IN (
    SELECT ANIMAL_ID
    FROM ANIMAL_OUTS
)
ORDER BY DATETIME ASC
LIMIT 3;
```

### 📝 오답노트
- 서브쿼리는 제외할 목록을 만들고 목록에서 포함되지 않는 것은 NOT IN 조건을 활용.
- 최대 3개는 ORDER BY와 LIMIT을 서브쿼리가 아닌 메인 쿼리에 작성해야함
- JOIN은 LEFT JOIN을 활용해서 작성 
```sql
SELECT
    I.NAME,
    I.DATETIME
FROM ANIMAL_INS AS I 
LEFT JOIN ANIMAL_OUTS AS O 
    ON I.ANIMAL_ID = O.ANIMAL_ID
WHERE O.DATETIME IS NULL 
ORDER BY I.DATETIME ASC
LIMIT 3;
```

<br>

---

<br>



### 70. 대여 기록이 존재하는 자동차 리스트 구하기 (Lv.3)

---

### 🏷️ **주제**
-  JOIN

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/157341

### 💡 **Point**
-  JOIN

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    DISTINCT(CR.CAR_ID) AS CAR_ID
FROM CAR_RENTAL_COMPANY_CAR AS CR
JOIN CAR_RENTAL_COMPANY_RENTAL_HISTORY AS RH
    ON CR.CAR_ID = RH.CAR_ID
WHERE CR.CAR_TYPE = '세단' 
    AND MONTH(RH.START_DATE) = 10
ORDER BY CAR_ID DESC;;

```

### 📝 오답노트
- JOIN 활용


<br>

---

<br>

