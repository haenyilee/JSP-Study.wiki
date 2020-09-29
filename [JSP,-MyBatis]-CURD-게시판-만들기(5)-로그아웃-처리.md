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