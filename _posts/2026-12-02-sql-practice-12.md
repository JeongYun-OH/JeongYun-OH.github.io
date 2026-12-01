---
title: "SQL 문제풀이 #12 - JOIN,GROUP BY"
date: 2026-12-02
categories: [Data,SQL 문제풀이]
tags: [SQL, 프로그래머스]
---

### 40. ROOT 아이템 구하기 (Lv.2)

---

### 🏷️ **주제**
- 조인

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/273710

### 💡 **Point**
- JOIN

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    I.ITEM_ID,
    I.ITEM_NAME
FROM ITEM_INFO AS I
JOIN ITEM_TREE AS T
    ON I.ITEM_ID = T.ITEM_ID
WHERE T.PARENT_ITEM_ID IS NULL
ORDER BY I.ITEM_ID ASC;

```

### 📝 오답노트
- IS NULL 활용 및 JOIN 활용

<br>

---

<br>

### 41.조건에 맞는 아이템들의 가격의 총합 구하기 (Lv.2)

---

### 🏷️ **주제**
-  SUM, SELECT 

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/273709

### 💡 **Point**
- SUM

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    SUM(PRICE) AS TOTAL_PRICE
FROM ITEM_INFO
WHERE RARITY = 'LEGEND';

```


<br>

---

<br>



### 42. 조건에 부합하는 중고거래 상태 조회하기 (Lv.2)

---

### 🏷️ **주제**
-  

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/164672

### 💡 **Point**
- CASE WHEN 

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    BOARD_ID,
    WRITER_ID,
    TITLE,
    PRICE,
    CASE `STATUS`
        WHEN 'SALE' THEN '판매중'
        WHEN 'RESERVED' THEN '예약중'
        WHEN 'DONE' THEN '거래완료'
    END AS `STATUS`
FROM USED_GOODS_BOARD
WHERE CREATED_DATE = '2022-10-05'
ORDER BY BOARD_ID DESC;

```

### 📝 오답노트
- CASE WHEN 활용법
```sql
CASE 컬럼
    WHEN '조건' THEN '값'
    WHEN '조건' THEN '값'
    ELSE '미입력'          
END AS 테이브 
```
- ELSE 필요없다면 삭제하고 CASE WHEN END AS 만 작성

<br>

---

<br>



### 43. 자동차 평균 대여 기간 구하기 (Lv.2)

---

### 🏷️ **주제**
-  

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/157342

### 💡 **Point**
- GROUP BY

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    CAR_ID,
    ROUND(AVG(DATEDIFF(END_DATE, START_DATE)+1),1) AS AVERAGE_DURATION
FROM CAR_RENTAL_COMPANY_RENTAL_HISTORY
GROUP BY CAR_ID
HAVING AVG(DATEDIFF(END_DATE, START_DATE)+1) >=7
ORDER BY AVERAGE_DURATION DESC, CAR_ID DESC;;

```

### 📝 오답노트
- BigQuery: DATE_DIFF(종료일, 시작일, DAY) → 단위는 따옴표 없이 DAY
- MySQL: DATEDIFF(종료일, 시작일)
- 시작일과 종료일을 모두 포함해서 세는 기간이면 +1
- 그룹별 조건(평균, 합계 등)은 WHERE가 아니라 HAVING
  - WHERE에 집계 함수를 쓰면 오류 1111 (Invalid use of group function)
- HAVING 조건은 반올림 전 원본 값으로 비교하는 게 안전

오늘 CASE WHEN, DATEDIFF, HAVING
<br>

---

<br>
