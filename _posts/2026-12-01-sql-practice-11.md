---
title: "SQL 문제풀이 #11 - 서브쿼리"
date: 2026-12-01
categories: [Data,SQL 문제풀이]
tags: [SQL, 프로그래머스]
---

### 38. 조건에 맞는 개발자 찾기 (Lv.2)

---

### 🏷️ **주제**
- 서브쿼리

### 🔗 **링크**
- https://school.programmers.co.kr/learn/courses/30/lessons/276034

### 💡 **Point**
- BIT 연산, 서브쿼리

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    ID,
    EMAIL,
    FIRST_NAME,
    LAST_NAME
FROM DEVELOPERS
WHERE (SKILL_CODE & (
        SELECT SUM(CODE)
        FROM SKILLCODES
        WHERE NAME IN ('Python','C#')
    )) > 0 
ORDER BY ID ASC;

```

### 📝 오답노트
- bit는 2진수 값에 데이터를 분류해서 넣는 방법
- bit는 분해해서 어떤 데이터가 들어있는지 파악해야 함
- & = (컬럼 & 찾는 값), 두 데이터가 공통으로 있는 값만 남김(교집합)
  <br> ex) (SKILL_CODE & SKILLCODES에 있는 'Pyhon') - Python 값이 4라면 4가 있는 SKILL_CODE의 행을 가져옴
- 또는(하나라도): (컬럼 & 찾는 합계) > 0 => 예시에서 4이상의 컬럼 값을 모두 가져옴 5,6,7 등등 
- 모두(전부):     (컬럼 & 찾는 합계) = 찾는 합계 => 예시에서 4만 있는 컬럼을 가져옴
- 서브쿼리를 쓰는 이유 : DEVELOPERS 테이블에 스킬에 대한 정보가 없고, SKILLCODES 테이블에만 있기 때문에 

<br>

---

<br>

### 39. 업그레이드 된 아이템 구하기 (Lv.2)

---

### 🏷️ **주제**
-  서브쿼리

### 🔗 **링크**
- http://school.programmers.co.kr/learn/courses/30/lessons/273711

### 💡 **Point**
- JOIN 및 서브쿼리. 

---

<br>

### ✅ 문제 풀이

```sql
SELECT
    I.ITEM_ID,
    I.ITEM_NAME,
    I.RARITY
FROM ITEM_INFO AS I
JOIN ITEM_TREE AS T
    ON I.ITEM_ID = T.ITEM_ID              -- 아이템 정보 + 부모 ID 붙이기
WHERE T.PARENT_ITEM_ID IN (               -- 부모가
    SELECT ITEM_ID                        -- RARE 아이템 목록 안에 있으면
    FROM ITEM_INFO
    WHERE RARITY = 'RARE'
)
ORDER BY I.ITEM_ID DESC;

```

### 📝 오답노트
- 서브쿼리와 조인 활용
 <br> ①	괄호 안 서브쿼리	RARE 아이템의 ID 목록을 만듦 → (0, 1, 3, 4)
 <br> ②	JOIN ITEM_TREE	각 아이템 옆에 부모 ID를 붙임
 <br> ③	WHERE … IN (…)	부모 ID가 ① 목록에 있는 아이템만 남김
 <br> ④	SELECT, ORDER BY	남은 아이템의 정보를 ID 내림차순으로 출력

<br>

---

<br>
