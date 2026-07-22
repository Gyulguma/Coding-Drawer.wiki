### 1. 풀이 시간
- 6분 40초

### 2. 난이도
- 유형: `SELECT`
- 풀이법: ✅ 15분 이내  ⬜ 15분 이상
- 구현: ✅ 30분 이내  ⬜ 30분 이상
- 총평: ✅ Easy  ⬜ Normal  ⬜ Hard  ⬜ Hell

### 3. 문제 설명
- `BOOK` 테이블에서 출판년도가 `2021`년도이면서 카테고리가 `인문`인 데이터를 출판년도의 오름차순으로 출력하라.

### 4. 접근 방법
- 사용 알고리즘: `SELECT`
- 출판년도가 `DATE`타입이라 WHERE과 AND를 사용하였고 오름차순을 위해 `ORDER BY`를 사용하여 해결하였다.

### 5. 배운 점 / 느낀 점
- 출판년도 비교 시 '2021-00-00'을 사용하였는데, 없는 날짜라 오류가 날 수 잇어 되도록이면 `2021-01-01`을 사용하고 MYSQL의 경우 큰 따옴표는 `ANSI_QUOTES` 모드에서는 식별자로 해석돼 에러가 날 수 있으므로 문자 사용 시 작은 따옴표를 사용하는 것이 안전하다.

<br>

> [문제 링크](https://school.programmers.co.kr/learn/courses/30/lessons/144853) <br>
> [My Solution Code](https://github.com/Gyulguma/Coding-Drawer/blob/main/프로그래머스/1/144853. 조건에 맞는 도서 리스트 출력하기/)
