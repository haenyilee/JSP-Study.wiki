# 1. 기초 셋팅
## (1) 멤버 테이블 생성
```
DROP TABLE member;
CREATE TABLE member4(
    id VARCHAR2(20),
    pwd VARCHAR2(10) CONSTRAINT mem_pwd_nn NOT NULL,
    name VARCHAR2(34) CONSTRAINT mem_name_nn NOT NULL,
    email VARCHAR2(1000),
    birthday VARCHAR2(20) CONSTRAINT mem_bd_nn NOT NULL,
    post VARCHAR2(10) CONSTRAINT mem_post_nn NOT NULL,
    add1 VARCHAR2(200) CONSTRAINT mem_add1_nn NOT NULL,
    add2 VARCHAR2(100),
    tel VARCHAR2(20),
    content CLOB CONSTRAINT mem_cont_nn NOT NULL,
    CONSTRAINT mem_id_pk PRIMARY KEY(id),
    CONSTRAINT mem_email_uk UNIQUE(email),
    CONSTRAINT mem_tel_uk UNIQUE(tel)
);
```

```
ALTER TABLE member4 ADD admin CHAR(1) CHECK(admin IN('y','n'));
```

```
INSERT INTO member4 VALUES('hong','1234','홍길동','hong@naver.com','2000-01-01','000-000',
'서울시 강남구 역삼동','','010-0000-0000','나는 admin입니다','y');
COMMIT;
```

## (2) 폴더 및 JSP 생성하기
- webcontent안에 member폴더 만들기
- member폴더 안에 login.jsp, login_ok.jsp , logout.jsp , logout_ok.jsp 만들기

# 2. 로그인 처리하기
## main.jsp
(1) Java
- 사용자가 전송한 로그인 세션 id값 받기
  - 세션에 저장이 되면 데이터 값이 존재하지만, 저장이 안된 경우에는 null값을 가지고 있다. 
  - getAttribute메서드는 반드시 Object로 값을 받기 때문에 반드시 형변환을 해야한다.
```jsp
<%
String id=(String)session.getAttribute("id");
%>
```
- 로그인 된 경우, 안된경우 나눠서 화면 전환 처리하기
```jsp
String log_jsp="";
   	if(id==null)
   	{
   		log_jsp="../member/login.jsp";
   	}
   	else{
   		log_jsp="../member/logout.jsp";
   	}
```

(2) HTML : 화면 전환 결과 출력하기
- log_jsp.jsp include하기
```jsp
<jsp:include page="<%=log_jsp %>"></jsp:include>
```

## login.jsp
- <form> 태그로 값보내기
  - method : get/post(보안) 중에서 선택하기
  - action : 데이터를 받을 파일명 작성하기
  - ```</form>```의 위치 : 전송할 내용의 다음부분
```jsp
<form method=post action="post">
  <table>
   /* 중략 */
  </table>
</form>
```

- 일반 버튼으로 되어 있는 로그인 버튼을 데이터 보내는 유형으로 변경하기
```jsp
<input type=submit value="로그인" class="btn btn-sm btn-success">
```

## login_ok.jsp