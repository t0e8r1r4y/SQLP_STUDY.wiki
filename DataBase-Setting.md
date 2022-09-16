### 1. DBMS 선정

- 관계형 데이터베이스
- SQLP 시험 응시 목적으로 Oracle 베이스 세팅이 필요함 → oracle11g에 데이터 세팅
- 현업에서 해당 내용을 적용하기 위해서 MySQL, PostgreSQL 등도 세팅이 필요함 → mysql에 데이터 세팅

<aside>
🔥 docker image를 적극 활용하여 세팅을 간편하게 하고자 함

</aside>

### 2. 무료 SQL DB 툴

- DBeaver 사용
    
    [DBeaver](https://dbeaver.io/)
    
- 선정 이유
    - 여러 DB 마이그레이션이 용이함.
    - 사용하고자하는 DBMS plugin 설치 후 간편하게 여러 종류의 DB 사용가능
    - 실행 계획, 옵티마이저 비용 계산, 통계 정보 등을 UI tool에서 손쉽게 조회 가능

### 3. 데이터 셋 구축

- mysql로 제공된 데이터를 oracle로 마이그레이션하여 세팅
- oracle 데이터 셋
    1. docker image 내려받기
        
        ```bash
        docker pull terryakishin/sample_data_for_sqlp:latest
        ```
        
    2. 이미지 확인
        
        ```bash
        docker images
        
        # REPOSITORY                           TAG        IMAGE ID       CREATED          SIZE
        # terryakishin/sample_data_for_sqlp    latest     be3b7cad3c81   37 minutes ago   4.93GB
        ```
        
    3. docker container 실행
        
        ```bash
        docker run --name oracle11g-study -d -p 1521:1521 terryakishin/sample_data_for_sqlp
        ```
        
    4. 접속
        
        ```bash
        docker exec -it oracle11g-study bash
        root@118e70048991:/# sqlplus
        
        # user-name : study
        # password : 123456
        ```
        
    5. 데이터 확인
        
        ```sql
        SELECT COUNT(*) FROM EMPLOYEE;
        
        #  COUNT(*)
        #----------
        #    300024
        ```
        
