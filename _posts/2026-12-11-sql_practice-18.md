---
title: "SQL 문제풀이 #18 - JOIN,GROUP BY"
date: 2026-12-11
categories: [Data,SQL 문제풀이]
tags: [SQL, 프로그래머스]
---

### 71. 부서별 평균 연봉 조회하기 (Lv.3)

---

### 🏷️ **주제**
-  JOIN

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/284529

### 💡 **Point**
- JOIN

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    EM.DEPT_ID,
    DE.DEPT_NAME_EN,
    ROUND(AVG(EM.SAL),0) AS AVG_SAL  
FROM HR_EMPLOYEES AS EM
JOIN HR_DEPARTMENT AS DE
    ON EM.DEPT_ID = DE.DEPT_ID
GROUP BY EM.DEPT_ID
ORDER BY AVG_SAL DESC;
```

### 📝 오답노트
- JOIN을 할 때 '00별~' 기준으로 FROM 에서 테이블 가져오기.
- 이번 문제는 '부서별 ~' 이었기 때문에 부서 테이블을 가져오는 것이 더 좋았음



<br>

---

<br>

### 72. 오랜 기간 보호한 동물(1) (Lv.3)

---

### 🏷️ **주제**
- 서브쿼리

### 🔗 **링크**
-https://school.programmers.co.kr/learn/courses/30/lessons/131123

### 💡 **Point**
- 서브쿼리

---

<br>

### ✅ 문제 풀이

```sql
SELECT 
    FOOD_TYPE,
    REST_ID,
    REST_NAME,
    FAVORITES
FROM REST_INFO
WHERE (FOOD_TYPE, FAVORITES) IN (
    SELECT FOOD_TYPE, MAX(FAVORITES)
    FROM REST_INFO
    GROUP BY FOOD_TYPE
)
ORDER BY FOOD_TYPE DESC;
```

### 📝 오답노트
- 1. 서브쿼리로 음식종류별 최대 즐겨찾기수를 먼저 구한다. 
- 2. 원래 식당 테이블에서, 음식 종류와 즐겨찾기 수가 1번과 '둘 다 같은' 식당을 찾는다.
IN 으로 둘 다 맞는 값을 찾아야 함


<br>

---

<br>



### 73. 대장균의 크기에 따라 분류하기 1 (Lv.3)

---

### 🏷️ **주제**
-  CASE WHEN

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/299307

### 💡 **Point**
-  CASE WHEN

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    ID,
    CASE
        WHEN SIZE_OF_COLONY <= 100 THEN 'LOW'
        WHEN SIZE_OF_COLONY <= 1000 THEN 'MEDIUM'
        ELSE 'HIGH'
        END AS SIZE
FROM ECOLI_DATA 
ORDER BY ID ASC;
```

### 📝 오답노트
- CASE WHEN 활용할 때 간략하게 사용하기
- CASE 컬럼 WHEN 값 THEN 컬럼이 그 값과 같은지(=)만
- CASE WHEN 조건 THEN <,>, LIKE, IS NULL 등 모든 조건 사용




<br>

---

<br>

