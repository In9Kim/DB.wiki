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

 > 장점
 - 작은 driving table + inner table의 index 조건이 있다면 굉장히 빠름
 - 메모리 또는 디스크 소비가 적으므로 OLTP(Online transaction processing) 에 적합
 - non-equi join에도 적합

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

 > 장점
 - 대규모 테이블 결합할 때 적합
 
 > 단점
 - 메모리 소비량이 큰 OLTP에 부적합
 - 메모리 부족이 일어나면 temp 탈락 발생
 - equi join만 가능

### 4. SMJ(Sort Merge Join)
 > ![smj](https://user-images.githubusercontent.com/34940219/164473779-0591c7b6-b78a-41e1-80fd-0c5e861efc60.png)

 > 세부처리 방식
 1. 결합 대상 테이블들을 각각 결합 키로 정렬, 일치하는 키 찾으면 결합

 > 특징
 - 대상 테이블 모두 정렬해야하므로 NL Join보다 많은 메모리 소비
 - hash와 비교하면 규모가 다르지만, hash보다 많은 메모리를 사용하기도 함
 - 메모리 부족으로 temp 탈락이 발생하면 I/O 비용이 늘어나고 지연 발생할 위험 있음 (hash와 동일)
 - hash와 다르게 equi join(동등 조인) 뿐만 아니라 부등호를 사용한 결합에도 사용 가능 (부정 조건에는 사용 불가)
 - 원리적으로는 테이블이 결합키로 정렬되어있다면 정렬 생략 가능 (다만 sql에서 테이블에 있는 레코드의 물리적인 위치 알고있을때)

 > 유용한 경우
 - SMJ 결합 자체에 걸리는시간은 결합 대상 레코드 수가 많더라도 나쁘지 않지만, 테이블 정렬에 많은 시간과 리소스 요구할 가능성 있음
 - 정렬을 생략할 수 있는 경우라면 고려해볼 것(나머지 경우엔 nl과 hash과 우선)

 > 장점
 - 대규모 테이블 결합할 때 적합
 - non-equi join도 가능
 
 > 단점
 - 메모리 소비량이 큰 OLTP에 부적합
 - 메모리 부족이 일어나면 temp 탈락 발생
 - 정렬되어있지 않다면 비효율