**Join**

### 1. 정의
 - `Join`두개 이상의 테이블을 하나의 집합으로 만드는 연산이다.
 - 조인기법중 자주사용되는 조인은 NL JOIN, HASH JOIN, SORT MERGE JOIN등이 있다.
 - 위 조인 기법은 Optimizer가 선택 가능한 결합 알고리즘이다.

### 2. NL(Nested Loops) JOIN
 > ![nl](https://user-images.githubusercontent.com/34940219/164012730-99f71d47-0e1d-458e-992f-278f1daf7399.png)
 > ![nl_1](https://user-images.githubusercontent.com/34940219/164013460-d3556bd4-e0a5-41de-8d98-25d0a5372b9c.png)
 - 중첩 반복을
 사용하는 알고리즘
 - SQL에서 결합은 한 번에 두 개의 테이블만 결합하므로 본질적으로 이중 반복과 같은 의미
 - Random Access 방식으로 데이터를 조회함 (ex.index scan)