# 테이블 생성
```
CREATE TABLE databoard4(
   no NUMBER,
   name VARCHAR2(34) CONSTRAINT db4_name_nn NOT NULL,
   subject VARCHAR2(1000) CONSTRAINT db4_sub_nn NOT NULL,
   content CLOB CONSTRAINT db4_cont_nn NOT NULL,
    pwd VARCHAR2(10) CONSTRAINT db4_pwd_nn NOT NULL,
   regdate DATE DEFAULT SYSDATE,
   hit NUMBER DEFAULT 0,
   filename VARCHAR2(260),
   filesize NUMBER DEFAULT 0,
   CONSTRAINT db4_no_pk PRIMARY KEY(no)
);
```

```oracle
INSERT INTO databoard7(no,name,subject,content,pwd,filename)
VALUES(1,'홍길동','마이바티스 curd이용법','JSP include가 있는 경우 처리방법','1234',' ');COMMIT;
```

# jsp만으로 만들게 되면?
- 

# cos.jar
- 파일 업로드 라이브러리

# config.xml
- src에 파일 생성
- 마이바이트 dtd복붙

- 트랜젝션 처리방법
1. 자동처리 : 일반적으로 많이 사용 => JDBC 
2. 수동처리 : 프로그래머가 처리 => MANAGED

- 데이터소스 두가지 타입
1. UNPOOLED : 요청하때마다 오라클 연결하고 결과값을 가지고 오면 오라클 연결 해제를 시키는 것
  - 단점 : 연결하는 시간이 만히 소모되어 연결이 지연될 수 있다.
2. POOLED : 미리 DBCD(Connecion)을 만들어두어 연결하고 요청시마다 연결된 커넥션을 넘겨주는 방식
  - 장점 : 연결하는 시간이 소모되지 않는다.
  - 장점2 : 커넥션 객체를 제어할 수 있다.
  - 일반적으로 웹프로그램에서 많이 사용함

- mapper : SQL문장이 어디 있는지 확인하기 위함
  - XML에 저장되어 있는 데이터가 많으면 속도가 저하되기 때문에 분산해서 작성해야함
  - XML만 가지고 코딩하는 프레이워크였던 스트럿츠는 속도가 느려서 속도 빠른 스프링으로 전환되는 추세가 있었다.

# db.properties
- ```변수=값```형식으로 이루어져 있음
- 마이바티스나 스프링은 기본 디폴트 폴더가 src이기 때문에 이곳에 파일을 넣어주면 자동으로 인식할 수 있음

# VO등록
- 오라클과 자바 데이터형 잘 매칭시키기
  - BFILE , BLOB은 경로명만 주고 경로를 읽을 수 있게 한다.
  - Inputstream(IO)
- 데이터 보호 : 캡슐화 방식 , 변수 은닉화 , 외부 연결시에 getter/setter활용
```
Cf.<객체 지향의 3대 특성>
1. 캡슐화,은닉화
2. 상속 , 포함
3. 오버라이딩 , 오버로딩
```

# mabatips플러그인 설치해서 mapper파일 제작
- preparedstatement : 전송하는 기능
- parametertype : ?에 값을 채워주는 기능
  - ?가 한개일 경우, 일반 데이터형 주면된다.
  - ?가 여러개일 경우에는, java.util.Map(hashmap)을 쓸건지 DataBoardVO를 쓸건지 정해야한다.
- resultset : 결과값을 받는 기능

- 태그는 반드시 한 개의 SQL문장만 작성해야한다.(CURD)
- 페이지를 나눠서 처리해야 하니까 인라인 뷰를 준다
- id는 중복이 되면 안되는 식별자이다.
  - 문자를 앞에서 시작해야 한다
  - 숫자는 뒤에 올 수 있다.
