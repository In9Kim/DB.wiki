**Index**

### 1. 정의
 - `색인`어떤 내용에 대해 빨리 찾아보기 위해 먼저 보는 것
 - 책의 목차를 생각하면 쉬움 (ex.책의 목차가 없으면 FTS(Full Table Scan), 있으면 Index 기능)
 - 데이터베이스의 테이블에 대한 검색 속도를 향상시켜주는 자료구조

### 2. 목적
 - 대용량 데이터 조회 시 Select 조회 속도 향상 위함
 - Index 컬럼 기준으로 Sorting이 되어서 저장 되어있음
 - 단 Insert, Update, Delete 시 성능을 조금 희생 (index obj에 적재된 데이터에 대해서도 갱신을 시켜줘야하기 때문)
(index엔 update 개념이 없어 delete 후 insert함)
 - 결합 index를 생성할 때 분별력이 높은걸 선행으로 설정할것(ex. id가 먼저)

### 3. 저장 공간
 - Index도 하나의 DB 객체
 - Oracle에선 스키마 객체

### 4. 명령어
 - 생성 : Create index "인덱스명" on "테이블명(컬럼명)";
 - 삭제 : Drop index "인덱스명";

### 5. 검색에 사용하는 알고리즘
 > B-Tree
 - 이진탐색 트리 종류 중 Balanced Tree의 약자
 - 일반 이진탐색과 달리 균형을 이룸
 - 왼쪽은 작은 값, 오른쪽은 큰 값
 - 첫째로 조건을 찾기 위해 수직 검색하고, 이후 수평 검색 한다

### 6. Clustered Index, Non-Clustered Index
 > Clustered Index(군집 index)

![CLUSTERED_INDEX](https://user-images.githubusercontent.com/34940219/163718733-baa39d76-ac5f-47e6-bcb5-46406b745f64.png)

 - PK 생성시 자동 생성
 - 테이블당 1개만 존재
 - 데이터가 정렬된 상태
 - 키 값과 page ID 한세트로 구성
 - 인덱스 페이지는 루트 페이지부터 리프 페이지(데이터 페이지)로 구성된다.


 > Non-Clustered Index(비 군집 index)

![non-CLUSTERED_INDEX](https://user-images.githubusercontent.com/34940219/163811976-8f68c977-8cb1-43f5-b4a4-73f61262e730.png)

 - Unique 제약조건으로 컬럼 생성시 자동 생성
 - root 노드부터 검색할 대상에 대해서 하나씩 찾아나감
 - Leaf 페이지에 데이터를 직접 갖고 있지 않음
 - 노드로 구분되며, 키와 다음 노드의 주소값을 갖고 있음
 - 정렬이 되어있지 않음
 - 인덱스 페이지는 루트 페이지부터 리프 페이지, 데이터 페이지(heap 영역)로 구성된다.
 - Clustered Index에 비해 약간 느리고, insert,delete,update 시 부하 적음

### 7. 카디널리티
 > 어떤 컬럼에 인덱스를 생성해야하는가?
 - 중복된 수치가 낮은것

### 8. 주의사항
 - 사용하지 않는 index는 삭제(insert,delete,update 부하 방지)

### 9. 출처
 - https://rebro.kr/167
