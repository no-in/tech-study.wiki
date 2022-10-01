## 📖  데이터베이스 JOIN

## 💡  Join이란?

- 두 개 이상의 테이블을 서로 연결하여 데이터를 검색할 때 사용하는 방법

- 두 개의 테이블을 마치 하나의 테이블인 것처럼 보여준다.


## 📌 JOIN의 종류

💡[너무 좋은 사이트 참조](https://doh-an.tistory.com/30)

![image](https://user-images.githubusercontent.com/49789734/193398004-9d6e003d-354c-4cdb-b21c-4df5c4377b1d.png)

#### (INNER) JOIN

- 기준 테이블과 조인 테이블 모두에 조인 컬럼 데이터가 존재해야 조회됨 (ON절)

````````
SELECT Sales.*, Countries.Country
FROM Sales
JOIN Countries
ON Sales.CountryID = Countries.ID
````````

![image](https://user-images.githubusercontent.com/49789734/193398108-915b5239-e724-453d-8a42-15c857bb11a2.png)

####  Left (Outer) Join

- 왼쪽 테이블을 기준으로 일치하는 행만 결합되고, 일치하지 않는 부분은 null 값으로 채워짐

````````
SELECT *
FROM instructor
LEFT OUTER JOIN teaches 
ON instructor.id = teaches.id
````````

![image](https://user-images.githubusercontent.com/49789734/193398206-ed50a7e2-05dd-44d7-8d04-9c894e21e93c.png)

####  Right (Outer) Join

![image](https://user-images.githubusercontent.com/49789734/193398276-cb62bb80-f41f-412a-848a-827c28308e1f.png)

####  Cross Join

- 곱집합
- 두 테이블 데이터의 모든 조합
- 테이블1의 row * 테이블2의 row 개수만큼의 row를 가진 테이블 생성

![image](https://user-images.githubusercontent.com/49789734/193398327-cec7b252-c9b4-46a2-a0f6-7adf7de09bb1.png)
