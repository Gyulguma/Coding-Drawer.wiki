### 1. 풀이 시간
- 5분 24초

### 2. 난이도
- 유형: `SELECT문`
- 풀이법: ✅ 15분 이내  ⬜ 15분 이상
- 구현: ✅ 30분 이내  ⬜ 30분 이상
- 총평: ✅ Easy  ⬜ Normal  ⬜ Hard  ⬜ Hell

### 3. 문제 설명
- 일일 요금 테이블이 주어질 때, `SUV`차량의 평균 일일 요금을 구하라. **소수점 첫번째자리에서 반올림**하고 **`AVERAGE_FEE`라는 이름으로 출력**하라.

### 4. 접근 방법
- 사용 알고리즘: `SELECT문`, `ROUND`, `AVG`, `AS`
- 단순 `SELECT문`이었으며, 평균, 소수점, 이름 처리 작업을 해주면 되는 간단한 문제였다.

### 5. 배운 점 / 느낀 점
- `GROUP BY`를 사용할 때는 `AVG`, `COUNT` 등 계산 함수를 사용하는 칼럼 외에 다른 칼럼이 있을 때라는 것을 잊고 있었다.
- `HAVING`은 `GROUP`처리된 칼럼에 대한 조건문임을 잊지말자.

<br>

> [문제 링크](https://school.programmers.co.kr/learn/courses/30/lessons/151136) <br>
> [My Solution Code](https://github.com/Gyulguma/Coding-Drawer/blob/main/프로그래머스/1/151136. 평균 일일 대여 요금 구하기/)
