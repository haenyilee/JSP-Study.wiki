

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