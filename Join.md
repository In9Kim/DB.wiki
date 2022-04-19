**Join**

### 1. 정의
 - `Join`두개 이상의 테이블을 하나의 집합으로 만드는 연산이다.
 - 조인기법중 자주사용되는 조인은 NL JOIN, HASH JOIN, SORT MERGE JOIN등이 있다.
 - 위 조인 기법은 Optimizer가 선택 가능한 결합 알고리즘이다.

### 2. NL(Nested Loops) JOIN
 > ![nl](https://user-images.githubusercontent.com/34940219/164012730-99f71d47-0e1d-458e-992f-278f1daf7399.png)
 > ![nl_1](https://user-images.githubusercontent.com/34940219/164013460-d3556bd4-e0a5-41de-8d98-25d0a5372b9c.png)
 
 > 세부처리 방식
 1. 결합 대상 테이블(Table_A)에서 레코드를 하나씩 반복해가며 스캔 (Driving Table) (Table_B는 Inner Table이라고 부름)
 2. Driving Table의 레코드 하나마다 Inner Table 레코드를 하나씩 스캔해서 결합 조건에 맞으면 리턴
 3. 1,2번 반복

 > 중첩 테이블간의 역할
 - Driving Table은 최대한 조건을 걸어 데이터 개수를 줄이는게 좋음
 - Inner Table은 결합키로 유일한 값이 존재한 경우가 좋음

 > 정의
 - 중첩 반복을 사용하는 알고리즘
 - SQL에서 결합은 한 번에 두 개의 테이블만 결합하므로 본질적으로 이중 반복과 같은 의미
 - Random Access 방식으로 데이터를 조회함 (ex.index scan)

 > 단점
 - Inner Table이 너무 큰 경우 속도가 지연될 수 있음