### 1. 풀이 시간
- 23분 50초

### 2. 난이도
- 유형: `구현`, `문자열 파싱`
- 풀이법: ✅ 15분 이내  ⬜ 15분 이상
- 구현: ✅ 30분 이내  ⬜ 30분 이상
- 총평: ✅ Easy  ⬜ Normal  ⬜ Hard  ⬜ Hell

### 3. 문제 설명
- `M`명의 사람이 순서대로 돌아가며 숫자를 차례대로 말한다. 이때 숫자는 `0`부터 시작하며 두 자릿수 이상의 숫자는 한 자리씩만 말한다. 예를 들어 `10`의 경우 해당 사람이 `1`, 다음 사람이 `0`을 말한다. 이 규칙대로 숫자를 말하면 `[0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 1, 0, 1, 1, 1, 2...]`가 된다. 또한, `N`진법을 통해 게임을 진행할 수있다. 예를 들어, `2`진수로 진행한다면 `[0, 1, 1, 0, 1, 1, 1, 0, 0, 1, 0, 1...]`이 된다. 진법은 `2~16`진법이 가능하며 `10~16`은 `A~F`로 표현한다. 게임이 진행되는 동안 `P`번째 사람이 `T`번 차례 동안 말할 모든 숫자를 출력하라.

### 4. 접근 방법
- 사용 알고리즘: `구현`, `문자열 파싱`
- `N`진법으로 모든 숫자를 표현한 뒤 이어붙인 후, 그 길이가 $M * T$ 이상이 되면 `P`번째 사람이 말할 숫자를 구해서 출력하였다.

### 5. 배운 점 / 느낀 점
- 숫자를 `N`진법으로 구하는 메소드를 구현하였는데, `Integer.toString(int i, int redix)`라는 함수가 있다는 것을 알게 되었다.
- 직접 구현한 메소드는 아래와 같으며 시간 복잡도는 $O(log_T N)^2$이 된다. 이때 `String`의 생성 비용을 없애기 위해 `StringBulder`의 `append()`와 `reverse()`를 사용했다면 $O(log_T N)$로 줄일 수 있었을 것이다.
```
    private String change(int number, int target) {
        String result = "";
        
        while(number > 0) {
            int idx = number%target;
            result = num[idx] + result;
            number /= target;
        }
        
        return result;
    }
```

- 참고로 `Integer.toString(int i, int redix)`의 시간 복잡도도 $O(log_T N)$이다.
<br>

> [문제 링크](https://school.programmers.co.kr/learn/courses/30/lessons/17687) <br>
> [My Solution Code](https://github.com/Gyulguma/Coding-Drawer/blob/main/프로그래머스/2/17687. ［3차］ n진수 게임/［3차］ n진수 게임.java)
