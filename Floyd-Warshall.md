# Floyd-Warshall
## 유형
### 최단거리, 모든 지점에서 다른 모든 지점까지의 최단 경로를 모두 구해야 하는 경우
## 계산량
### O(N<sup>3</sup>): 3중 for 문. N이 작을 때 가능.
## 문제
### [백준 11404 플로이드](https://www.acmicpc.net/problem/11404)
## 코드
~~~
import math

n = int(input())
m = int(input())

n_list = [[0] * n for _ in range(n)]
for i in range(n):
    for j in range(n):
        if i != j:
            n_list[i][j] = math.inf
for _ in range(m):
    a, b, c = list(map(int, input().split()))
    n_list[a-1][b-1] = min(n_list[a-1][b-1], c)

# Aij = min(Aij, Aik + Akj)
for k in range(n):
    for i in range(n):
        for j in range(n):
            n_list[i][j] = min(n_list[i][j], n_list[i][k] + n_list[k][j])

for i in range(n):
    for j in range(n):
        if n_list[i][j] == math.inf:
            n_list[i][j] = 0

for i in range(n):
    print(*n_list[i])
~~~
## 참고 자료
### [블로그](https://freedeveloper.tistory.com/385)