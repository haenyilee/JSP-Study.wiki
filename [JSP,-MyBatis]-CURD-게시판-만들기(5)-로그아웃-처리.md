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


## nav.jsp table-hover적용하기
- <head> 부터 <nav>까지 적용하기