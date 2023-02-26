# Knapsack
## 유형
### 담을 수 있는 최대 무게(K)가 정해진 배낭이 있고 각각의 무게(w)와 가치(v)가 주어진 물건 N개가 주어졌을 때, 배낭에 담은 물건들의 가치가 최대가 되도록 하게 물건을 고르는 방법을 찾는 문제
## 계산량
### $O(N \times K)$: 계산량 적음
## 문제
### [백준 12865번: 평범한 배낭](https://www.acmicpc.net/problem/12865)
## 코드
~~~
# 백준 제출: 수정 "f.readline()" --> "input()"
# K 무게 이하가 되도록 하면서, 가치를 최대화하여 최대 가치를 출력
f = open('input.txt', mode = 'r')
N, K = list(map(int, f.readline().split())) # N: 물품의 수, K: 최대 무게
data = []
for _ in range(N):
    data.append(list(map(int, f.readline().split()))) # 무게, 가치

value = [[0 for _ in range(K+1)] for _ in range(N+1)]

for i in range(1, N+1):
    w, v = data[i-1]
    for j in range(1, K+1):
        if j - w >= 0:
            value[i][j] = max(value[i-1][j], value[i-1][j-w] + v)
        else:
            value[i][j] = value[i-1][j]

print(value[N][K])
~~~
## 참고자료
### [블로그](https://propercoding.tistory.com/50)