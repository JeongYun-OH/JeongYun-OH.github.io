---
title: "SQL 문제풀이 #10 - GROUP BY"
date: 2026-11-30
categories: [Data,SQL,SQL 문제풀이]
tags: [SQL, 프로그래머스]
---

### 36. 연도 별 평균 미세먼지 농도 조회하기 (Lv.2)

---

### 🏷️ **주제**
- GROUP BY

### 🔗 **링크**
- http://school.programmers.co.kr/learn/courses/30/lessons/284530

### 💡 **Point**
- GROUP BY

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    YEAR(YM) AS YEAR,
    ROUND(AVG(PM_VAL1),2) AS PM10,
    ROUND(AVG(PM_VAL2),2) AS `PM2.5`
FROM AIR_POLLUTION 
WHERE LOCATION2 ='수원'
GROUP BY YEAR(YM)
ORDER BY YEAR ASC;;

```

### 📝 오답노트
- 별칭(AS;alias)에 소수점이 포함되어 있으면 ``(백틱)으로 감싸주어야 함 



<br>

---

<br>

### 37. 조건에 맞는 사원 정보 조회하기 (Lv.2)

---

### 🏷️ **주제**
-  

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/284527

### 💡 **Point**
- JOIN 및 GROUP BY 함수. 

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    SUM(GR.SCORE) AS SCORE,
    GR.EMP_NO,
    EM.EMP_NAME,
    EM.POSITION,
    EM.EMAIL
FROM HR_GRADE AS GR 
    JOIN HR_EMPLOYEES AS EM ON GR.EMP_NO = EM.EMP_NO
GROUP BY GR.EMP_NO
ORDER BY SUM(GR.SCORE) DESC
LIMIT 1


```

### 📝 오답노트
- 오타 주의. 최상급, TOP 설정할 때는 ORDER BY 와 LIMIT 함께 활용

<br>

---

<br>
