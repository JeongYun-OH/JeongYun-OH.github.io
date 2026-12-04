---
title: "SQL 문제풀이 #14 - JOIN,GROUP BY"
date: 2026-12-04
categories: [Data,SQL 문제풀이]
tags: [SQL, 프로그래머스]
---

### 47. 진료과별 총 예약 횟수 출력하기 (Lv.2)

---

### 🏷️ **주제**
- GORUP BY

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/132202

### 💡 **Point**
- GROUP BY 

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    MCDP_CD AS `진료과 코드`,
    COUNT(*) AS `5월예약건수`
FROM APPOINTMENT
WHERE APNT_YMD >= '2022-05-01' AND APNT_YMD <'2022-06-01'
GROUP BY MCDP_CD
ORDER BY  `5월예약건수`, `진료과 코드` ASC;


```

### 📝 오답노트
- WHERE 은 GROUP BY 전에 작성
- 백틱(``)은 이름(식별자)에 붙인다. 컬럼명, 테이블명, 별칭. 특수문자(.,하이픈 등)과 띄어쓰기, 숫자가 포함된 이름이 있을 때 활용
- 작은 따옴표('')는 데이터에 붙여서 활용한다.
- TIMESTAMP 기간 조건을 활용할 때는 이상(`>=`), 미만(`<`) 범위로 활용하기(시간까지 모두 포함하기 위해서) 

<br>
```sql
WHERE APNT_YMD >= '2022-05-01'      -- 5월 1일 0시 0분부터
  AND APNT_YMD <  '2022-06-01'      -- 6월 1일 0시 0분 직전까지
```

<br>

---

<br>

### 48. 재구매가 일어난 상품과 회원 리스트 구하기 (Lv.2)

---

### 🏷️ **주제**
- GROUP BY

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/131536

### 💡 **Point**
- GROUP BY

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    USER_ID,
    PRODUCT_ID
FROM ONLINE_SALE
GROUP BY USER_ID, PRODUCT_ID
HAVING COUNT(PRODUCT_ID) >=2
ORDER BY USER_ID ASC, PRODUCT_ID DESC;

```

### 📝 오답노트
- GROUP BY 와 서브쿼리 차이
- 묶은 결과를 그대로 보여주면 GROUP BY, 거기에 조건이 필요하면 HAVING
- 묶은 값을 원래 행에 다시 붙이거나, 결과를 또 집계하는 것. 서브쿼리 / WITH 
=> 원래 데이터에 추가로 붙이는 값이면 서브쿼리 및 WITH 활용

<br>

---

<br>



### 49. 상품 별 오프라인 매출 구하기 (Lv.2)

---

### 🏷️ **주제**
-  JOIN, GROUP BY

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/131533

### 💡 **Point**
- JOIN, GROUP BY

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    P.PRODUCT_CODE,
    SUM((P.PRICE * O.SALES_AMOUNT)) AS SALES
FROM PRODUCT AS P
JOIN OFFLINE_SALE AS O
    ON P.PRODUCT_ID = O.PRODUCT_ID
GROUP BY P.PRODUCT_CODE
ORDER BY SALES DESC, P.PRODUCT_CODE ASC; 

```

### 📝 오답노트
- 산술 연산자 곱하기 : *, 나누기 : /, 나머지 : % 또는 MOD(a,b)
<br>

---

<br>



### 50. 가격대 별 상품 개수 구하기 (Lv.2)

---

### 🏷️ **주제**
-  JOIN, GROUP BY

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/131530

### 💡 **Point**
- JOIN, GROUP BY

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    FLOOR(PRICE/10000) * 10000 AS PRICE_GROUP,
    COUNT(*) AS PRODUCTS
FROM PRODUCT
GROUP BY FLOOR(PRICE/10000)
ORDER BY PRICE_GROUP ASC;

```

### 📝 오답노트
- '규칙이 일정한 구간'이라는 점을 파악해서 문제를 접근
- 1만원으로 나누고 나머지를 버린 뒤 다시 1만원을 곱한다. 
- MYSQL에서 버리는 함수 FLOOR()를 활용

<br>

---

<br>


### 51. 카테고리 별 상품 개수 구하기 (Lv.2)

---

### 🏷️ **주제**
-  GORUP BY, LEFT

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/131529

### 💡 **Point**
- GORUP BY, LEFT

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    LEFT(PRODUCT_CODE,2) AS CATEGORY,
    COUNT(*)
FROM PRODUCT
GROUP BY LEFT(PRODUCT_CODE,2) 
ORDER BY CATEGORY ASC;

```

### 📝 오답노트
- 문자열 일부 추출 LEFT(문자열, 글자수), RIGHT(문자열, 글자수) SUBSTRING(문자열, 시작, 길이)

<br>

---

<br>
