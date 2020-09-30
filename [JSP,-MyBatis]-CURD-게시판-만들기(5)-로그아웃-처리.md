# 로그아웃 처리하기
## logout.jsp
- HTML 모양 잡기

- 관리자일 때와 일반유저일때 나눠서 처리하기
```jsp
<tr>
       <td>
         <%
         	String admin=(String)session.getAttribute("admin");
         	if(admin.equals("y"))
         	{
         %>
         		<b><font color=blue>관리자</font></b>
         <%
         	}
         	else
         	{
         %>
         		<b><font color=blue>일반</font></b>
         <%
         	}
         %>
       </td>
</tr>
```

- 로그아웃 버튼에 <form>태그 주기
  - 로그아웃 클릭하면 logout_ok.jsp로 이동하기

## logout.jsp
(1) session에 등록된 데이터 전체 삭제하기
```jsp
<%			
	session.invalidate();
%>
```

(2) main.jsp로 이동하기
```jsp
<%	
	response.sendRedirect("../main/main.jsp");
%>
```

# 메뉴 흐름 제어하기
- 회원, 마이페이지


## nav.jsp table-hover적용하기
- ```<head>``` 부터 ```<nav>```까지 적용하기

- 로그인되면 => 회원가입, 아이디찾기, 비밀번호 찾기 대신 회원수정, 회원탈퇴 메뉴 활성화하기
  - id=null이면 로그인되지 않은 상태임
```jsp
 <%
 	String id=(String)session.getAttribute("id");
 
 %>
```
```jsp
 <ul class="dropdown-menu">
        <%
        	if(id==null)
        	{
        %>
	          <li><a href="#">회원가입</a></li>
	          <li><a href="#">아이디찾기</a></li>
	          <li><a href="#">비밀번호찾기</a></li>
        <%
        	}
        	else
        	{
        %>
        		<li><a href="#">회원수정</a></li>
         		<li><a href="#">회원탈퇴</a></li>
        <%
        	}
        %>
</ul>
```

- 로그인 안된 상태면, 영화 예매 기능 비활성화 하기
```jsp
      <%
      	if(id!=null)
      	{
      %>
	      <li><a href="#">영화추천</a></li>
	      <li><a href="#">영화예매</a></li>
	      <li><a href="#">마이페이지</a></li>
      <%
      	}
      %>
```

- 어드민 계정 정보도 받아오기
```jsp
String admin=(String)session.getAttribute("admin");
```

- 어드민 계정이면 마이페이지 대신 예매 현황이 보이도록 하기
```jsp
      <%
      	if(id!=null)
      	{
      %>
	      <li><a href="#">영화예매</a></li>
	      <li><a href="#">영화추천</a></li>
	      <%
	      	if(admin.equals("n"))
	      	{
	      %>
	      		<li><a href="#">마이페이지</a></li>
	      <%
	      	}
	      	else
	      	{
	      %>
	      		<li><a href="#">예매 현황</a></li>
	      <%
	      	}
	      %>
```



## home.jsp애서 사용자가 클릭한 포스터 번호 쿠키로 넘기기
```
<a href="../movie/cookie.jsp?&no=<%=vo.getNo()%>">
```


## cookie.jsp 생성해서 쿠키값 모으기
- 사용자가 클릭한 no값 받기
```jsp
<%
 	String no=request.getParameter("no");
 	MovieVO vo= MovieDAO.movieDetailData(Integer.parseInt(no));
 %>   
```

- 쿠키 저장하기
  - 쿠키의 값으론 받을 수 있는 것은 String 뿐이다.
```jsp
<%
Cookie cookie = new Cookie("m"+no,vo.getPoster());
%>
```

- cookiesetpath??
```jsp
<%
cookie.setPath("/");
%>
```


- 쿠키 유지 기간 정하기
```jsp
<%
cookie.setMaxAge(60*60*24);
%>
```

- 클라이언트의 컴퓨터로 저장된 쿠키값 전송하기
  - 현재 로컬호스트가 서버로 설정되어 있음
```jsp
<%
response.addCookie(cookie);
%>
```

- mode=8으로 쿠키 넘기기
```jsp
<%
response.sendRedirect("../main/main.jsp?mode=8&no="+no);
%>
```


## home.jsp에서 최신에 본 영화 정보 쿠키를 활용해서 보여주기
(1) Java
- 쿠키 읽기
```jsp
<%
List<String> cList=new ArrayList<String>();
Cookie[] cookies=request.getCookies();
%>
```

- 쿠키 값 가져오기
  - 쿠키 값을 여러개 저장되어 있기 때문에 배열로 받아야 한다.
```jsp
<%
for(int i=0;i<cookies.length;i++)
   	{
   		if(cookies[i].getName().startsWith("m"))
   		{
   			cList.add(cookies[i].getValue());
   		}
   	}
%>
```

(2) HTML
- 쿠키값이 없으면 "방문 기록이 없습니다" 출력하기

- 쿠키 값이 있으면 