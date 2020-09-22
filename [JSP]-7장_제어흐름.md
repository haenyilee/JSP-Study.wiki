## 제어 흐름
- 화면 이동
- 화면 조립


#### ```<jsp:include>``` : jsp파일 여러개를 묶어서 한 화면으로 만들어준다
- include : jsp안에 다른 jsp를 원하는 위치에다가 출력해줄때 쓰는 형식이다.
- spring에서도 사용하는 기능이다.
- 여러개의 jsp가 모여있는데 어떤 jsp든 상관없이 request를 공유할 수 있다.
- main.jsp로 보내야 request가 항상 공유된다?
- <jsp:include> : jsp마다 따로 실행한 다음에 html만 묶어주는 역할 수행
- <%@include%> : jsp를 미리 묶어서 합쳐진 jsp를 컴파일 하는 것
  - 단점 : 변수가 동일하면 error를 발생시킨다. 

#### ```<jsp:forward>```
- 화면은 이동 : request를 사용할 수 있음
- JSP만 가지고 짜는 Model1구조에서는 forward는 거의 사용하지 않음, MVC구조에서 사용한다.
- 대소문자를 구분하니 주의하기
- ```<Resource />````
- 커넥션 풀 : 미리 Connection 객체를 만들어서 

#### ```<jsp:sendRedirect>```
- 화면 이동 , request가 초기화 된다.

## VO
- JSP : 새로운 데이터형 만들기 , 여러 데이터를 모아서 관리 (Bean)
- MyBatis : 데이터를 모아서 전송하는 것을 목적으로 함 (DTO)
- Spring : 값을 저장하는 클래스 (~VO)

## server.xml
- 경로 : 
- ```<Context>```뒤에 ```/```를 지우고 ```</Context>```를 추가한다