# 액션태그 : ```<jsp: ~ >```
- ```<jsp:include>```
- ```<jsp:useBean>```
- ```<jsp:setProperty>```

# 액션태그의 목적은?
```
	String name=request.getParameter("name");
	String no = request.getParameter("no");
	String subject=request.getParameter("subject");
	String content=request.getParameter("content");
	String pwd=request.getParameter("pwd");
	
	DataBoardVO vo= new DataBoardVO();
	vo.setNo(Integer.parseInt(no));
	vo.setName(name);
	vo.setSubject(subject);
	vo.setContent(content);
	vo.setPwd(pwd);
```
위의 코딩과 같이 vo에 값을 채워주는 과정을 하나로 줄여주기 위함이다.