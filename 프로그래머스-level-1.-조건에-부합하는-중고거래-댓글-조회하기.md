### 1. 풀이 시간
- 12분 12초

### 2. 난이도
- 유형: `SELECT문`
- 풀이법: ✅ 15분 이내  ⬜ 15분 이상
- 구현: ✅ 30분 이내  ⬜ 30분 이상
- 총평: ✅ Easy  ⬜ Normal  ⬜ Hard  ⬜ Hell

### 3. 문제 설명
- `2022년 10월`에 작성한 게시물의 댓글을 조회하시오. **댓글 작성일 오름차순**, **게시글 제목 오름차순**으로 정렬하시오.

### 4. 접근 방법
- 사용 알고리즘: `SELECT문`, `DATE_FORMAT`
- `WHERE`절로 `JOIN`을 했고, 작성일 출력 시 시간도 포함되어, **날짜만 나오도록** `DATE_FORMAT`을 사용했다.

### 5. 배운 점 / 느낀 점
- `DATE_FORMAT`을 통해 날짜 출력 형식을 정할 수 있다. 그리고 `JOIN`을 사용할 수도 있고 `WHERE`절을 사용할 수도 있으니 아래 차이점을 알아두자.
- 일단 성능 상 차이는 없지만, JOIN이 표준이다.
- `WHERE절` (암시적 조인)
  ```
  FROM table1, table2
  WHERE table1.id = table2.id
  ```
  - **LEFT/RIGHT JOIN**을 표현할 수 없다.
  - `WHERE절`에 `JOIN 조건`을 빼먹으면 모든 행이 곱해지는 **카테시안 곱**이 발생한다.
- `JOIN` (명시적 조인) ⭐
  ```
  FROM table1
  INNER JOIN table2 ON table1.id = table2.id
  ```
  - 테이블을 결합하는 조건과 데이터를 필터링하는 조건이 분리되어 있다.
  - 더 명확하고 유지보수하기 쉽다. 실수 가능성이 적다.

<br>

> [문제 링크](https://school.programmers.co.kr/learn/courses/30/lessons/164673) <br>
> [My Solution Code](https://github.com/Gyulguma/Coding-Drawer/blob/main/프로그래머스/1/164673. 조건에 부합하는 중고거래 댓글 조회하기/)
