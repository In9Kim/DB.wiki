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

 > 특징
 - 중첩 반복을 사용하는 알고리즘
 - SQL에서 결합은 한 번에 두 개의 테이블만 결합하므로 본질적으로 이중 반복과 같은 의미
 - Random Access 방식으로 데이터를 조회함 (ex.index scan)

 > 단점
 - Inner Table이 너무 큰 경우 속도가 지연될 수 있음


### 3. Hash JOIN
 >![hash](https://user-images.githubusercontent.com/34940219/164244207-b885f469-501b-4d2b-9fa1-7314590c6067.png)


 > Hash란?
 - 데이터를 다루는 기법 중에 하나로 검색과 저장이 아주 빠르게 진행 됨
 - 데이터의 value 값을 배열의 인덱스인 정수로 변환함
 - ex) hello라는 문자열 정수형 key 값 변환 -> h + e + l + l + 0 -> 532(hash code)

 > 세부처리 방식
 1. 작은테이블 스캔하고, 결합 키에 해시 함수를 적용해서 `해시값`으로 변환
 2. 이어서 다른 테이블(큰 테이블)을 스캔하고, 결합 키가 해시값에 존재하는지 확인하는 방법으로 결합
 3. hash join은 테이블 간의 크기 차이가 나지 않을때 사용(둘 다 클 때)

 > 특징
 - 결합 테이블로부터 해시테이블을 만들어 활용하므로, NL Join에 비해 메모리 크게 소모
 - 메모리가 부족하면 저장소를 사용하므로 지연 발생
 - 출력되는 해시값은 입력값의 순서를 알지 못하므로, 동등 조인(Equi Join)에만 사용
 - NL join과 달리 Random Access를 하지 않음

 > 유용한 경우
 - NL join에서 적절한 Driving 테이블이 존재하지 않은 경우
 - Driving 테이블은 존재하지만 Inner Table의 컬럼 수가 너무 많은 경우
 - Inner Table 내에 index가 없는 경우
 - `NL join이 효율적이지 않을 때 차선책`

 > 주의 점
 - 야간 배치를 수행할 때 좋음
 - FTS 수행 시간 고려(양쪽 테이블 모두 읽어서 Join 해야 하기 때문)