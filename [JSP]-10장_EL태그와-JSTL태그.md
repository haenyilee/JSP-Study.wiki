## MVC구조
- M : JAVA
- V : JSP
- C : Servlet

# EL태그
- el : Express Language
- 화면을 출력할때 사용한다.
- 실무에서는 자바와 HTML을 분리해서 사용한다.
- HTML만으로는 자바에서 가지고 오는 데이터를 출력할 수 있는 기능이 없기 때문에, 출력할 수 있는 기능을 제공해주는 대표적인 프로그램이 EL이다.
- 제어문이 HTML에는 존재하지 않기 때문에 태그 형식으로 제어문을 제공하는 것을 JSTL이라고 한다.
  - JSTL : Java Standard Tag Library 
- EL + JSTL = 스프링에서 출력용으로 사용하는 프로그램
- 스프링은 데이터베이스와 기타 자바 기능을 관리하고 출력은 JSP가 담당한다. 이때 JSP에서 사용되는 것이 EL과 JSTL이다.
- EL을 사용하게 되면 ```<%= %>```이 사라지고 ```${}```를 사용한다.
- JSP 출력 태그 종류 : ```<%= %>``` , ```out.println```
- 선언문( ```<%@ %>``` )은 사라지지 않는다.
- ```${자바의 일반변수}``` (X) , ```${requestScope.key명}``` (O)

## EL 표현식
- ```<% request.getParameter() %>``` 대신 ```${key명칭}```을 사용하는 것을 EL표현식이라고 한다.
- request, session, application에 데이터 값을 담아줘야 한다.
- {}사이에는 key이름이 들어가야 한다.
- key를 입력하면 결과값을 출력한다. 
- 변수명을 작성하지 않도록 유의한다.
- (request/session/application)Scope. 부분은 생략이 가능하다.
- 이때 key명칭이 중복된다면 1. request ▶ 2. session ▶ 3. application 순으로 값을 출력한다.

- 문자열 결합 : ```${i+="문자열"}```
  - ```${i}문자열``` 으로 보통 작성한다.

#### 1. ```${requestScope.id}```
- ```request.getAttribute("id")```와 같은 코딩
- 한 개의 JSP에서 사용이 가능하다.
- 한 번 사용하고 버리는 경우에 ```request.setAttribute()```

#### 2. ```${sesisonScope.id}```
- ```sesison.getAttribute("id")```와 같은 코딩
- 프로젝트 내 모든 JSP에서 사용이 가능함
- 여러 개의 JSP에서 공통으로 사용되는 데이터가 있는 경우에 ```session.setAttribute()```

#### 3. ```${applicationScope.id}``` 
- ```application.getAttribute("id")```와 같은 코딩


#### 4. ```${parm.id}``` = ```request.getParameter("id")```
- set/getParameter는 사용자가 요청한 데이터를 받을 때 사용한다.
- set/getAttribute는 사용자가 요청한 데이터 외의 다른 데이터를 받을 때 사용한다.

```jsp
<h1>request에 있는 데이터 출력</h1>
이름(방식1):<%=request.getAttribute("name") %> <br>
이름(방식2):${requestScope.name} <br>
이름(방식3):${name} <br>

성별:${sex }<br>

<h1>session에 있는 데이터 출력</h1>
이름(방식2):${sessionScope.name1} <br>
이름(방식3):${name1} <br>

성별:${sex1 }<br>

<h1>application에 있는 데이터 출력</h1>
```

# JSTL 태그
## maven라이브러리 다운로드
- 라이브러리를 관리하는 프로그램이 maven임
- JSTL : https://mvnrepository.com/artifact/javax.servlet/jstl/1.2
- Standard : https://mvnrepository.com/artifact/taglibs/standard/1.1.2


## JSTL(Java Standard Tag Library)의 종류
- XML로 제작하기 때문에 여는태그, 닫는태그, 따옴표 작성에 유의해야 한다.
- core : 변수 설정 , 제어문 , URL , 파일 이동
- format : 문자변환 ,  날짜변환 , 숫자변환
- fn : 문자열함수 , 컬렉션함수를 제어
- xml : XML파싱(manager.java)
- sql : 오라클 연결

## 태그 라이브러리 선언
- ```<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>```
- ```<%@ taglib prefix=fmt" uri="http://java.sun.com/jsp/jstl/fmt" %>```
- ```<%@ taglib prefix="fn" uri="http://java.sun.com/jsp/jstl/functions" %>```

## core
#### 1. 변수 선언

- ```<c:set var="키" value="값">```
- ```request.setAttribute("id",admin)```와 같은 코딩이다.
- var는 key , value에는 데이터 값이 들어간다.



#### 2. 제어문
#### (1) ```<c:if test="조건문">결과값</c:if>``` <br>
- test : 조건을 저장하는 속성
- XML은 없는 속성을 사용하면 error발생한다.
- else를 나타내는 속성이 없다.
  - 일반적으로 다중 if문, 선택조건문을 사용할 때는 <c:choose>를 사용한다.

#### (2) ```<c:for var="i" begin="1" end="10" step="1">```
- var : 변수명
- begin : 초기값
- end : 조건
  - ```<=```이 포함되어 있다.
- step : 증가식
  - 음수는 사용이 불가하다
  - 증가는 가능하지만, 감소는 불가능 하다.
  - step=1은 생략이 가능하다.
- ```for(int i=1;i<=10;i++```와 같은 코딩이다.

#### (3) ```<c:forEach var="vo" items="list">```
- items : 배열이나 컬렉션이 사용된다.
```
<c:forEach var="i" begin="1" end="10" step="1">
	${i }&nbsp;
</c:forEach>
```


#### (4) ```<c:forTokens var="s" values="red,green,blue,black,yellow" delims=",">```
- values : 자를 문자열
- delims : 구분 문자



#### (5) ```<c:choose>```
- switch문장, 다중 if문에 사용한다.
```
<c:choose>
	<c:when test=="조건">처리문장</c:when>
	<c:when test=="조건">처리문장</c:when>
	<c:otherwise>디폴트</c:otherwise>		
</c:choose>
```

#### 3. 파일이동
(1) ```<c:redirect url="이동할 주소">``` <br>
- ```response.sendRedirect("")```

(2) ```<c:import>``` <br>
- ```<c:set>```
- ```<c:forEach>```
- ```<c:if>``` : ```<c:else>```는 없다.
- ```<c:choose>```
- ```<c:redirect>```


## EL에서 사용하는 연산자 
- 제어문(조건문) 사용 시에 필요하다.
#### 1. 산술연산자
#### (1) ```+```
- 순수하게 숫자만 계산한다 (문자열 결합의 기능은 없다!)
- 문자열이 있는 경우 자동으로 숫자형으로 변환한다(```Integer.parseInt()```)
- null이 있는 경우 0으로 취급한다.
```JSP
${10+10}=20
${10+"10"}=20
${null+10}=10
${10+"10 "}=오류
${10+="10"}=1010
```

#### (2) ```-```
```JSP
${10-10}=0
${10-"10"}=0
${null-10}=-10
```

#### (3) ```/```
- 0으로 나눌 수 없다
- 정수/정수=실수
- div를 사용할 수 있다.
```JSP
${5/2}=2.5
${5 div 2}=2.5
```

#### (4) ```%```
- 나머지를 구한다
- mod라고 사용할 수 있다.
```JSP
${5%2}=1
${5 mod 2}=1
```

#### 2. 비교연산자
- 결과값이 true / false
- 조건문에 사용된다.

#### (1) ```==```
- 문자열도 ==으로 비교한다.
- eq로 대체 사용할 수 있다.

#### (2) ```!=```
- 문자열도 !=으로 비교한다
- ne로 대체 사용할 수 있다.

#### (3) ```<=```
```jsp
${7<=8}
${7 le 8}
```

#### (4) ```>=```
```jsp
${7<=8}
${7 ge 8}
```

#### (5) ```< , >```
- < 는 lt이다.
- > 는 gt이다.
```jsp
${7<8}
${7 lt 8}
```


#### 3. 논리연산자
#### (1) ```&&``` 
- and로 대체사용 가능하다

#### (2) ```||```
- or로 대체사용 가능하다

#### (3) ```!```
- not으로 대체사용 가능하다


#### 삼항연산자
```jsp
<c:set var="sex" value="1"/>
${sex==1?"남자":"여자" }
<!-- 결과값 : 남자 -->
```


#### 문자열 결합
```jsp
<c:set var="msg1" value="Hello"/>
<c:set var="msg2" value="JSP(JSTL,EL)"/>
${msg1+=msg2 }
```

## 실습해보기
#### 1~10까지 짝수만 출력하기

```jsp
<c:forEach var="i" begin="1" end="10">
	<c:if test="${i%2==0 }">
		${i }&nbsp;
	</c:if>
</c:forEach>
```

#### 1~10까지 홀수만 출력하기

```jsp
<c:forEach var="i" begin="1" end="10">
	<c:if test="${i%2 ne 0 }">
		${i }&nbsp;
	</c:if>
</c:forEach>
```

## format