---
title: "SQL 문제풀이 #15 - GROUP BY, HAVING"
date: 2026-12-06
categories: [Data,SQL 문제풀이]
tags: [SQL, 프로그래머스]
---

### 52. 3월에 태어난 여성 회원 목록 출력하기 (Lv.2)

---

### 🏷️ **주제**
- SELECT

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/131120

### 💡 **Point**
- SELECT

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    MEMBER_ID,
    MEMBER_NAME,
    GENDER,
    DATE_FORMAT(DATE_OF_BIRTH, '%Y-%m-%d') AS DATE_OF_BIRTH
FROM MEMBER_PROFILE
WHERE MONTH(DATE_OF_BIRTH) = 3
    AND TLNO IS NOT NULL
    AND GENDER = 'W'
ORDER BY MEMBER_ID ASC;

```

### 📝 오답노트
- 날짜 형식은 DATE_FORMAT



<br>

---

<br>

### 53. 가격이 제일 비싼 식품의 정보 출력하기 (Lv.2)

---

### 🏷️ **주제**
- 서브쿼리

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/131115

### 💡 **Point**
- 서브쿼리

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    PRODUCT_ID,
    PRODUCT_NAME,
    PRODUCT_CD,
    CATEGORY,
    PRICE
FROM FOOD_PRODUCT
WHERE PRICE = 
(SELECT 
    MAX(PRICE)
FROM FOOD_PRODUCT)

```

### 📝 오답노트
- 서브쿼리 활용.
- 가장 비싼 식품의 식품을 중첩 서브쿼리 활용해서 가장 비싼 식품이 바뀌어도
언제든지 쿼리가 적용 가능하도록 작성

<br>

---

<br>



### 54. DATETIME에서 DATE로 형 변환 (Lv.2)

---

### 🏷️ **주제**
-  SELECT

### 🔗 **링크**
-https://school.programmers.co.kr/learn/courses/30/lessons/59414

### 💡 **Point**
-  SELECT

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    ANIMAL_ID,
    NAME,
    DATE_FORMAT(DATETIME, '%Y-%m-%d')
FROM ANIMAL_INS
ORDER BY ANIMAL_ID ASC; 

```

### 📝 오답노트
- SELECT , DATETIEM 알맞은 포맷으로 바꾸기



<br>

---

<br>



### 55. 입양 시각 구하기(1) (Lv.2)

---

### 🏷️ **주제**
-  GROUP BY

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/59412

### 💡 **Point**
- GROUP BY

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    HOUR(DATETIME) AS HOUR,
    COUNT(*) AS `COUNT`
FROM ANIMAL_OUTS
WHERE HOUR(DATETIME) >= 9 AND HOUR(DATETIME) < 20
GROUP BY HOUR(DATETIME)
ORDER BY HOUR 
```

### 📝 오답노트
- HAVING을 활용할 수 있음. 다만 묶기 전에 거를 수 있는 조건이라 WHERE이 더 자연스러움

<br>

---

<br>


### 56. NULL 처리하기 (Lv.2)

---

### 🏷️ **주제**
- NULL 처리

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/59410

### 💡 **Point**
- NULL 처리

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    ANIMAL_TYPE,
    IFNULL(NAME, 'No name') AS NAME,
    SEX_UPON_INTAKE
FROM ANIMAL_INS
ORDER BY ANIMAL_ID ASC

```

### 📝 오답노트
- IFNULL 대신 활용 가능한 함수 
- COALESCE(NAME, 'No name') AS NAME
- IF (NAME IS NULL ,'No name', NAME) AS NAME

<br>

---

<br>


### 57. 중성화 여부 파악하기 (Lv.2)

---

### 🏷️ **주제**
- IF 문

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/59409

### 💡 **Point**
- NULL 처리

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    ANIMAL_ID,
    NAME,
    IF(SEX_UPON_INTAKE LIKE '%Neutered%' or SEX_UPON_INTAKE LIKE '%Spayed%', 'O','X') AS 중성화
FROM ANIMAL_INS
ORDER BY ANIMAL_ID

```

### 📝 오답노트
-
<br>

---

<br>



### 58. 중복제거하기 (Lv.2)

---

### 🏷️ **주제**
- DISTINCT, COUNT

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/59408

### 💡 **Point**
- DISTINCT

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    COUNT(DISTINCT(NAME)) AS `count`
FROM ANIMAL_INS

```

### 📝 오답노트
- 중복 제거는 DISTICT

<br>

---

<br>


### 59. 동물 수 구하기 (Lv.2)

---

### 🏷️ **주제**
- SELECT

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/59406

### 💡 **Point**
- DISTINCT

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    COUNT(DISTINCT(NAME)) AS `count`
FROM ANIMAL_INS

```

### 📝 오답노트
- 수 구하기 = COUNT(*)

<br>

---

<br>



### 60. 이름에 el이 들어가는 동물 찾기 (Lv.2)

---

### 🏷️ **주제**
- LIKE

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/59047

### 💡 **Point**
- LIKE

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    ANIMAL_ID,
    NAME
FROM ANIMAL_INS
WHERE NAME LIKE '%EL%' 
    AND ANIMAL_TYPE = 'Dog'
ORDER BY NAME, ANIMAL_ID ASC;

```

### 📝 오답노트
- 요구하는 조건이 명확하지 않을 수 있다.
- 쿼리를 추출하는 사람이 조건을 잘 파악해야 한다.



<br>

---

<br>



### 61. 루시와 엘라 찾기 (Lv.2)

---

### 🏷️ **주제**
- IN

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/59046

### 💡 **Point**
- IN

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    ANIMAL_ID,
    NAME,
    SEX_UPON_INTAKE
FROM ANIMAL_INS
WHERE NAME IN ('Lucy', 'Ella', 'Pickle', 'Rogan', 'Sabrina', 'Mitty')
ORDER BY ANIMAL_ID ASC;
```

### 📝 오답노트
- IN 활용



<br>

---

<br>




### 62. 동명 동물 수 찾기 (Lv.2)

---

### 🏷️ **주제**
- GROUP BY, HAVING

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/59041

### 💡 **Point**
- GROUP BY, HAVING

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    NAME,
    COUNT(*) AS `COUNT`
FROM ANIMAL_INS
WHERE NAME IS NOT NULL
GROUP BY NAME
HAVING COUNT(NAME) >= 2 
ORDER BY NAME ASC;
```

### 📝 오답노트
- WHERE이 없어도 됨.
- GROUP BY 이후 NULL 그룹은 하나로 묶임. COUNT에서 NULL은 계산하지 않아서 0으로 변함. HAVING 조건에서 자동으로 통과되기 때문에 제외됨
다다만, 지금도 "이름없는 동물 제외"라는 조건이 한눈에보이기 때문에 좋은 쿼리



<br>

---

<br>

### 63. 고양이와 개는 몇 마리 있을까 (Lv.2)

---

### 🏷️ **주제**
- GROUP BY, HAVING

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/59040

### 💡 **Point**
- GROUP BY, HAVING

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    ANIMAL_TYPE,
    COUNT(*)
FROM ANIMAL_INS 
GROUP BY ANIMAL_TYPE
HAVING ANIMAL_TYPE IN ('Dog','Cat')
ORDER BY ANIMAL_TYPE ASC;
```

### 📝 오답노트
- GROUP BY, HAVING



<br>

---

<br>


### 64. 동명 동물 수 찾기 (Lv.2)

---

### 🏷️ **주제**
- 서브쿼리

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/59038

### 💡 **Point**
- GROUP BY, HAVING

---

<br>

### ✅ 문제 풀이

```sql
SELECT DATETIME 
FROM ANIMAL_INS
WHERE DATETIME = (
SELECT
    MIN(DATETIME)
FROM ANIMAL_INS)
ORDER BY DATETIME ASC;
```

### 📝 오답노트
- 서브 쿼리 활용
- 가장 먼저 들어온 동물 관련해서 이후에도 변하지 않는 쿼리 작성


<br>

---

<br>
- 2단계까지 문제풀이 완료. <br>
- 대부분 SELECT 문을 스스로 추출할 수 있고 중첩 서브쿼리도 필요할 때 불러올 수 있게 되었다. <br>
- 기초적인 GROUP BY, HAVING, JOIN 문도 활용할 수 있다. 3단계,4단계에서는 WITH 문, JOIN 등의 고급 문법의 활용을 높이는 것에 집중하기
