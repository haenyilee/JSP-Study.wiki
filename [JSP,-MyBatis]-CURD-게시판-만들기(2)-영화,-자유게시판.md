# 영화 출력 셋팅
## main.jsp에서 mode7 include하기
- 사용자가 요청할때마다 jsp파일을 변경해주는 역할 수행하므로, <br>
Controller역할을 수행한다고 볼 수 있다.

## movie폴더에 home.jsp생성

## movie-mapper.xml파일 생성하기
- SQL문장이 작성되는 공간이다.

## config.xml에 생성된 매퍼 등록하기
```
<mapper resource="com/sist/dao/movie-mapper.xml"/>
```

## MovieVO만들기

## MovieDAO만들기
- static block을 주는 이유 : 자동 초기화가 될 수 있게 하기 위함이다.
- xml에 주석이 한글로 되어 있기 때문에 2바이트씩 읽어올 수 있는 Reader로 읽어와야한다.
- config.xml먼저 읽고 파싱을 한다.
  - Config.xml에 movie-mapper.xml은 꼭 등록되어 있어야<br>
data-board-mapper와 구분된다

- build라는 메서드가 파싱하는 메서드이다.
  - 이때 태그를 하나씩 읽어서 데이터만 추출하는 SAX파싱법을 수행한다.

- mybatis가 제공해준 태그와 속성을 반드시 사용해야 한다.
  - dtd에 태그와 속성이 정의되어 있다.

- XML을 이용하는 목적?
  - 마이바티스에 처리를 요청하는 내용들을 xml파일로 작성한다.
  - 자바 소스를 제공하지 않지만, 동작에 필요한 데이터를 XML에 올려주면 읽어가기 때문이다.
  - 라이브러리이기 때문에 컴파일된 소스만 보내주기 때문에 자바 소스를 공개하지 않는다.
  - 모든 라이브러리는 소스를 공개하지 않고 실행할 수 있는 기계어형식의 파일만 제공한다.
  - 컴퓨터가 읽어들이는 형식인 기계어, 즉 .class 파일형식만 넘겨준다(.java파일 제공 X)
  - 실무에서 배포할때도 자바 소스는 제공하지 않는다. 컴파일된 .class파일을 보내준다.
  - 배포할 때, war(웹을 묶어준것)파일 사용함 (*jar=자바를 묶어둔 것)
 



# 영화 목록 출력하기

## mapper에서 SQL문장 작성하기
(1) 영화 리스트 데이터 불러오기
- resultType에 vo를 등록한다.
  - 미리 등록할 수도 있다.

(2) 전체 페이지 구하기

(3) 카테고리별 데이터 가져오기

## DAO에서 실행하고 값 받기
- 자동으로 컬럼명과 VO의 변수명을 매칭해서 값을 넘겨준다. <br>
(1) 영화 리스트
(2) 전체 페이지
(3) 카테고리별 데이터

## home.jsp에서 화면에 출력하기
(1) Java
- 사용자 요청값 받기
  - page는 JSP의 내장객체이기 때문에 사용할 수 없다.
- Default Page지정하기
- 현재 페이지 지정하기
- 현재 페이지에 해당되는 데이터를 DAO에 요청하기
  - map은 데이터저장 공간인데, key와 실제값을 저장할 수 있다.
- totalpage 값 받기
- 사용자가 요청한 mno데이터 받기

(2) HTML
- 데이터 출력부분
- 페이지 부분
- index (cateno)
  - cateno가 0이면 전체 보여주기



# 영화 상세보기 출력하기
## detail.jsp 생성
- 모양만 잡기

## main.jsp에 include하기
- mode가 8번일때, detail.jsp 출력되어야 함

## home.jsp에서 사진 클릭하면 mode8로 넘어가도록 설정하기
## detail.jsp에서 데이터 출력
- 사용자가 요청한 no값 받기

## movie-mapper.xml에서 SQL문장 작성하기
- parameteType에는 SQL문장에서 #|${}에 들어갈 데이터의 데이터 type을 작성한다.

## DAO 작성하기
- selectOne은 {}안의 매퍼 문장이 row한 개를 가져올 때 사용한다.
- selectList는 {}안의 매퍼 문장이 row 여러개를 가져올 때 사용한다.

## detail.jsp 받은 값 출력하기
(1) Java

(2) HTML
- 공백주는 법 : ```&lt;``` 작성하기
- 동영상 실행하는 태그 : ```<embed>``` , ```<iframe>```
- 줄거리 출력하는 태그 : ```<pre style="white-space: pre-wrap;background-color:white;border:none">```


# 자유게시판 만들기
## table 생성하기
```
CREATE TABLE movie_board4(
     no NUMBER,
     name VARCHAR2(34) CONSTRAINT mb4_name_nn NOT NULL,
     subject VARCHAR2(1000) CONSTRAINT mb4_subject_nn NOT NULL,
     content CLOB CONSTRAINT mb4_content_nn NOT NULL,
     pwd VARCHAR2(10) CONSTRAINT mb4_pwd_nn NOT NULL,
     regdate DATE DEFAULT SYSDATE,
     hit NUMBER DEFAULT 0,
     CONSTRAINT mb4_no_pk PRIMARY KEY(no)
);
CREATE SEQUENCE mb4_no_seq
    START WITH 1
    INCREMENT BY 1
    NOCYCLE
    NOCACHE;
    
INSERT INTO movie_board4 VALUES (
    mb4_no_seq.nextval,
    '홍길동','8장','8장','1234',SYSDATE,0
);
INSERT INTO movie_board4 VALUES (
    mb4_no_seq.nextval,
    '홍길동','8장','8장','1234',SYSDATE,0
);
INSERT INTO movie_board4 VALUES (
    mb4_no_seq.nextval,
    '홍길동','8장','8장','1234',SYSDATE,0
);
INSERT INTO movie_board4 VALUES (
    mb4_no_seq.nextval,
    '홍길동','8장','8장','1234',SYSDATE,0
);
INSERT INTO movie_board4 VALUES (
    mb4_no_seq.nextval,
    '홍길동','8장','8장','1234',SYSDATE,0
);
INSERT INTO movie_board4 VALUES (
    mb4_no_seq.nextval,
    '홍길동','8장','8장','1234',SYSDATE,0
);
INSERT INTO movie_board4 VALUES (
    mb4_no_seq.nextval,
    '홍길동','8장','8장','1234',SYSDATE,0
);
INSERT INTO movie_board4 VALUES (
    mb4_no_seq.nextval,
    '홍길동','8장','8장','1234',SYSDATE,0
);
COMMIT;
```

## BoardVO 제작
- 목적 :  필요한 데이터 여러개를 모아서 한 번에 브라우저로 보내기 위해 직접 제작한다.
- ~Bean , ~DTO, ~VO 라는 이름으로 쓰인다.

## BoardDAO 제작
- date는 java.utill의 메서드임
- sql 컬럼명과 vo의 변수명이 불일치하면 마이바티스가 둘을 매칭하지 못해서 꼭 같게 설정해줘야함

## mapper 제작하기
- 새로 생성한 mapper파일은 xml에 등록해둬야 마이바티스가 읽어갈 수 있다.

## [freeboard]폴더에 list.jsp만들기
- 모양만 잡아둔다.

## main.jsp , nav.jsp와 연결시키기

## VO에 dbday 변수 추가하기
- 날짜를 simple-date 형식으로 변경해서 저장하기 위함임

## board-mapper에 SQL문장 작성하기
- 다른 매퍼 파일의 id와 같은 것을 주는 경우에도 오류가 발생하므로, <BR>
ID명칭을 다르게 줘야 한다.
  - 앞에 테이블 명을 붙여주면 충돌없이 ID를 지을 수 있다.
  - 마이바티스와 스프링은 먼저 XML을 다 읽기 때문에 XML이 틀릴 경우에는 구동이 안된다.

## DAO 작성


## [freeboard/list.jsp]
- import

(1) Java
- 사용자가 요청(전송)한 데이터는 톰캠이 모든 데이터를 묶어서 request라는 객체에 첨부한다.
- 모든 데이터가 request를 통해서 들어오는데, 이때 이 값을 받는 메소드를 `request.getParameter()`라고 한다.

- ```list.jsp?page=1```의 값을 받게 되면 ```request.getParameter("page");```의 결과값이 1이다.
- ```list.jsp``` 의 값을 받게 되면 ```request.getParameter("page");```의 결과값이 null이다.
  - ```if(strPage==null)```
- ```list.jsp?page=``` 의 값을 받게 되면 ```request.getParameter("page");```의 결과값이 ""(공백)이다.
  - ```if(strPage.equals(""))```

```jsp
	String strPage=request.getParameter("page");
	if(strPage==null)
		strPage="1";
```

- 현재 페이지 받기
```jsp
int curpage=Integer.parseInt(strPage);
```

- 사용자가 요청한 페이지의 첫번째 데이터와 마지막 데이터의 번호를 map으로 받아서 리스트로 묶어두기
```jsp
	Map map = new HashMap();
	int rowSize=10;
	int start=rowSize*(curpage-1)+1; // 오라클
	int end=rowSize*curpage;
	map.put("start", start);
	map.put("end", end);
	List<BoardVO> list = BoardDAO.freeBoardListData(map);
```
#### List
- ArrayList는 비동기화(섞여서 값을 가져오기 때문에 속도는 빠르지만 순서가 뒤섞여져서 값을 가져옴) 
이미 저장되어 있는 데이터를 사용할때 주로 사용함(오라클)
- Vector : 동기화(다 읽어서 저장이 된 후에 값을 가져옴)방식임, 속도가 느림
- LinkedList() : C언어 호환할 때 사용함


(2) HTML

# 새글 insert

## list.jsp에서 새글 추가 버튼 만들기
- 클릭하면 mode 10번인 insert.jsp로 넘어가야 한다.
```html
<a href="../main/main.jsp?mode=10" class="btn btn-sm btn-primary">새글</a>
```


## main.jsp에 mode10번 include하기
```jsp
<%
case 10:
 jsp="../freeboard/insert.jsp";
 break;
%>
```

## freeboard/insert.jsp 만들기
- 기존 것 복붙하기
- 첨부파일 기능 삭제
- <form method="post" action="../freeboard/insert_ok.jsp">로 변경하기

## freeboard/insert_ok.jsp 만들기
- 역할 : 사용자가 보내준 데이터를 받아서 DAO와 연결하고 list.jsp로 이동하기
- 사용자가 입력한 값 한글로 변환하기
```jsp
<%
	request.setCharacterEncoding("utf-8");
%>
```

- 메모리 할당하기
```JSP
<jsp:useBean id="vo" class="com.sist.dao.BoardVO">
</jsp:useBean>
```

- vo에 사용자가 보내준 값을 채우라고 명령 내리기
  - useBean의 id와 setProperty의 name이 꼭 일치해야함
```jsp
<jsp:setProperty name="vo" property="*"/>
```

- 자바코드로 변환하면 아래와 같음
```java
vo.setName(request.getParameter("name"));
vo.setNo(request.getParameter("no"));
// 이하 생략
```

- DAO에 값 넘겨주기
  - DAO에서 freeboardInsert를 만들어 줘야함
```JSP
<%
	BoardDAO.freeboardInsert(vo);
%>
```

## board-mapper에 SQL 쿼리문장 작성하기
```
<insert id="freeBoardInsert" parameterType="com.sist.dao.BoardVO">
 		INSERT INTO movie_board4 VALUES(
 			mb_no_seq.nextval,
 			#{name},
 			#{subject},
 			#{content},
 			#{pwd},
 			SYSDATE,
 			0
 )
</insert>
```

## DAO에서 freeBoardInsert만들기
```java
public static void freeBoardInsert(BoardVO vo)
	{
		SqlSession session=null;
		try {
			session=ssf.openSession(true);
			session.insert("freeBoardInsert",vo);
		} catch (Exception e) {
			e.printStackTrace();
		} finally {
			if(session!=null)
				session.close();
		}
	}
```

## freeboard/insert_ok.jsp에서 화면 이동시키기
```jsp
<%
response.sendRedirect("../main/main.jsp?mode=9");
%>
```


# 상세보기

## list.jsp 에서 제목 클릭하면 detail.jsp로 넘어가게 만들기
- <a> 태그 사용하기
- mode11을 detail.jsp로 설정
- no값도 반드시 넘겨줘야함 : 사용자가 클릭한 게시글이 뭔지 no로 넘겨줘야 함
```jsp
<td class="text-left" width=45%>
<a href="../main/main.jsp?mode=11&no=<%=vo.getNo()%>"><%=vo.getSubject() %></a>
</td>
```

## main.jsp에서 detail.jsp include하기
```jsp
case 11:
  jsp="../freeboard/detail.jsp";
  break;
```

## detail.jsp만들기
- board/detail.jsp와 동일하지만, 파일 첨부 기능만 지워주기
- 이 부분에 들어갈 내용은 board-mapper.xml에서 SQL문장을 작성해서 DAO에서 값을 가지고 와야 한다.


## board-mapper.xml에서 쿼리문장 작성하기
(1) 조회수 증가시키기
- parameterType : 게시물의 번호를 대입해줄 것이므로 int라고 작성한다.
```xml
<update id="freeBoardHitIncrement" parameterType="int">
 		UPDATE movie_board SET 
 		hit=hit+1
 		WHERE no=#{no} 
</update>
```

(2) 게시글 내용 데이터 읽기
```xml
<select id="freeBoardDetailData" resultType="com.sist.dao.BoardVO" parameterType="int">
 		SELECT no,name,subject,content,TO_CHAR(regdate,'YYYY-MM-DD') as dbday,hit
 		FROM movie_board4
 		WHERE no=#{no}
</select>
```

## DAO작성하기
- 반환타입 작성하기
```JAVA
public static BoardVO freeBoardDetailData(int no)
{
	BoardVO vo = new BoardVO();
	return vo;
}
```

- 조회수 증가시키기
```java
session.update("freeBoardHitIncrement",no);
```

- 게시글 상세 데이터 받기
```java
vo=session.selectOne("freeBoardDetailData",no);
```


## detail.jsp에서 화면에 출력하기
(1) Java

(2) HTML



## detail.jsp에 수정,삭제,목록 버튼 만들기
```jsp
<tr>
     <td colspan="4" class="text-right">
           <a href="../main/main.jsp?mode=12&no=<%=vo.getNo() %>" class="btn btn-xs btn-primary">수정</a>
           <a href="../main/main.jsp?mode=13&no=<%=vo.getNo() %>" class="btn btn-xs btn-success">삭제</a>
           <a href="../main/main.jsp?mode=9" class="btn btn-xs btn-danger">목록</a>
     </td>
</tr>
```

