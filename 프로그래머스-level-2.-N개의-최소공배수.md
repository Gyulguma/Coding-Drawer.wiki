### 1. 풀이 시간
- 15분 12초

### 2. 난이도
- 유형: `최대공약수(GCD)`, `최소공배수(LCM)`
- 풀이법: ✅ 15분 이내  ⬜ 15분 이상
- 구현: ✅ 30분 이내  ⬜ 30분 이상
- 총평: ✅ Easy  ⬜ Normal  ⬜ Hard  ⬜ Hell

### 3. 문제 설명
- `1`개 이상의 수가 주어질 때, **주어진 수들의 최소공배수**를 구하여라.

### 4. 접근 방법
- 사용 알고리즘: `최대공약수(GCD)`, `최소공배수(LCM)`
- 여러 수들 간의 `최대공약수`와 `최소공배수`를 구할 수 있는 지 확인하는 간단한 연습문제였다.

### 5. 배운 점 / 느낀 점
- **두 수 의 최대공약수(유클리드 호제법)**
  - $A$를 $B$로 나눈 나머지를 $r$이라 하자. 이때, $A$와 $B$의 최대공약수는 $B$와 $r$의 최대공약수와 같다.
  - $A$를 $B$로 나눈 나머지를 $r$, 다시 $B$를 $r$로 나눈 나머지를 $r'$라고 했을 때, 이를 반복하여 $r'$=0을 만족하는 순간의 $r$값이 $A$와 $B$의 최대공약수이다.
  ($b/r$ ... $r'$($r'=0$), $r=$최대공약수)
  ```java
  //반복문
  public int getGCD(int a, int b) {
    whlie(b != 0) {
      int temp = a%b;
      a = b;
      b = temp;
    }
    return a;
  }

  //재귀
  public static int gcd(int a, int b) {
    if (b == 0) return a;
    return gcd(b, a % b);
  }
  ```
- **여러 수의 최대공약수**
  - $A, B, C$의 최대공약수는 $A, B$의 최대공약수($S$)와 $C$의 최대공약수와 같다.
  ```java
  public int getGCD(int[] arr) {
    int result = arr[0];
    for (int i = 1; i < arr.length; i++) {
        result = gcd(result, arr[i]);
    }
    return result;
  }

  public static int gcd(int a, int b) {
    if (b == 0) return a;
    return gcd(b, a % b);
  }
  ```
- 두 수의 최소공배수
  - $A$와 $B$의 최소공배수는 $(A*B) / 최대공약수(A,B)$와 같다.
  ```java
  public int getLCM(int a, int b) {
    return (a * b) / gcd(a, b);
  }
  ```
- 여러 수의 최소공배수
  - $A, B, C$의 최소공배수는 $A, B$의 최소공배수($S$)와 $C$의 최소공배수와 같다.
  ```java
  public int getLCM(int[] arr) {
    int result = arr[0];
    for (int i = 1; i < arr.length; i++) {
        result = lcm(result, arr[i]);
    }
    return result;
  }

  public static int lcm(int a, int b) {
    return (a * b) / gcd(a, b);
  }
  ```

<br>

> [문제 링크](https://school.programmers.co.kr/learn/courses/30/lessons/12953) <br>
> [My Solution Code](https://github.com/Gyulguma/Coding-Drawer/blob/main/프로그래머스/2/12953. N개의 최소공배수/N개의 최소공배수.java)
