---
title: "SQL 문제풀이 #9 - JOIN, GROUP BY"
date: 2026-11-29
categories: [Data,SQL,SQL 문제풀이]
tags: [SQL, 프로그래머스]
---

### 33. 월별 잡은 물고기 수 구하기 (Lv.2)

---

### 🏷️ **주제**
- GROUP BY

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/293260

### 💡 **Point**
- GROUP BY

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    COUNT(ID) AS FISH_COUNT,
    MONTH(TIME) AS MONTH
FROM FISH_INFO
GROUP BY MONTH(TIME)
ORDER BY MONTH ASC;

```

### 📝 오답노트
- 문법은 FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> ORDER BY -> LIMIT 순으로 실행
- GROUP BY 에는 MONTH(TIME)을 작성, ORDER BY는 SELECT에서 AS로 별칭을 붙이 MONTH 값 설정 가능

<br>

---

<br>

### 34. 물고기 종류 별 잡은 수 구하기 (Lv.2)

---

### 🏷️ **주제**
-  

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/293257

### 💡 **Point**
- JOIN 및 GROUP BY 함수. 

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    COUNT(B.ID) AS FISH_COUNT,
    A.FISH_NAME AS FISH_NAME
FROM FISH_NAME_INFO AS A
    JOIN FISH_INFO AS B ON A.FISH_TYPE = B.FISH_TYPE
GROUP BY A.FISH_TYPE
ORDER BY COUNT(B.ID) DESC ;

```

### 📝 오답노트
- SELECT에 쓴 일반 컬럼은 GROUP BY에도 넣는 습관 들이기 (GROUP BY A.FISH_TYPE, A.FISH_NAME)
- LEFT JOIN은 왼쪽이 기준. 결과 단위(00별)가 되는 목록 테이블을 FROM에 두는 습관들이기

<br>

---

<br>

### 35. 노선별 평균 역 사이 거리 조회하기 (Lv.2)

---

### 🏷️ **주제**
-  

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/293257

### 💡 **Point**
- GROUP BY 함수. 

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    ROUTE,
    CONCAT(
	    ROUND(SUM(D_BETWEEN_DIST),1),
	    'km'
    ) AS TOTAL_DISTANCE,
    CONCAT(
	    ROUND(AVG(D_BETWEEN_DIST),2),
	    'km'
    ) AS AVERAGE_DISTANCE
FROM SUBWAY_DISTANCE
GROUP BY ROUTE
ORDER BY TOTAL_DISTANCE DESC;

```

### 📝 오답노트
- 코드 길어질 때는 행을 나눠서 정리하기
