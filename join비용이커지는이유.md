## 📖  join 비용이 커지는 이유

## 📌 JOIN 단점 

테이블을 너무 여러개로 쪼개면 조인이 많아집니다. 음,, 뭐,, 우리가 일상적으로 많이보는건 3개정도의 조인인데,, 
10개를 조인한다고 생각해보면,, 듣기만 해도,,,  모든 컬럼과 모든 데이터들을 전부 조회하기 때문에 속도가 느려질 수 밖에 없습니다. 

우리가 최소한으로 할 수 있는 방법은 2가지, 결국 데이터 양을 먼저 줄여볼 수 있습니당..
- 서브쿼리로 필요한 만큼만 먼저 추출
- 또 서브쿼리에서 필요한 컬럼만 그룹바이로 미리 묶는다면 훨씬 좋을거다.

#### 💡 [서브쿼리,뷰,테이블 비교](https://schatz37.tistory.com/3)

- 서브쿼리의 단점: 인덱싱이 없어서 느릴수도 있다. 서브쿼리가 '일시적인 테이블' 이라는 특성을 가지기 때문에 비용이 있다.. 하지만 이경우는 조인의 필터링으로 사용 좋다.


## 📌 JOIN 연산 종류



### 💡 [Nested-Loop(개인적인 생각 정리됨 GOOD)](https://schatz37.tistory.com/2)
### 💡 [Sort-Merge, Hash](https://dataonair.or.kr/db-tech-reference/d-guide/da-guide/?mod=document&uid=305)
### 💡 [3가지 왜 필요한지 설명](https://m.blog.naver.com/jwyoon25/221288655539)

## 📌 JOIN 비교

<img width="706" alt="image" src="https://user-images.githubusercontent.com/49789734/193398738-ddf9e9bd-8f58-432d-912f-389093904e70.png">
