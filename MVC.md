# MVC
- Model
- View
- Controller
- Model과 View는 항상 Controller를 거쳐야 한다.
- Model과 View의 갯수는 일치해야 한다. 

## Model 1 vs Model 2
![model 1 vs model 2](https://img1.daumcdn.net/thumb/R720x0.q80/?scode=mtistory2&fname=http%3A%2F%2Fcfile21.uf.tistory.com%2Fimage%2F25538C3959703C862C0BDD)

- 비교

|----|:장점:|:단점:|
|모델1|기능과 JSP의 직관적인 연결|로직 코드와 뷰 코드가 혼합되어 <br> 코드가 복잡해지고 유지보수가 어렵다.|
|모델2|컨트롤러 서블릿에서 집중적인 작업 처리가 가능하고 <br> 확장이 용이하다|작업량이 많다.--------------|


# 초기 셋팅
- M/C : Java로 구성할 예정이다.
  - Controller를 Spring처럼 제작해서 사용할 예정이다.
- V : JSP로 구성할 예정이다.

## 프로젝트 제작
- JavaResources - Library - JRE System Library - properties - Workspace defaultJRE
- web.xml 추가

## Java 패키지 제작
- model : 데이터 읽기, 사용자 요청을 처리하는 기능을 담당한다.
- controller : 사용자 요청을 받아서 model에 연결해 데이터를 가지고 온 뒤, jsp로 전송하는 기능을 담당한다.
  - 스프링에서 지원하는 기능이기 때문에, 차후에는 만들 필요 없다.
  - 브라우저에서 들어오는 값을 받을 때는 JSP/Servlet 둘 중에 하나만 사용해야 한다.
  - JSP는 소스가 공개되는 단점이 존재하기 때문에 대부분 Servlet을 사용한다.
  - Servlet코드는 화면 출력용이 아니고, 연결과 보안용이다. 

## Web 폴더 제작
- view : controller로부터 결과값을 전송 받아서 화면에 출력하는 기능을 담당한다.
  - JSP로 제작된다.

