- 톰캣이 번역하는 .class 파일 위치
servercore > tmp1 > work > catalina > 

# Model interface를 메소드화하고, Controller를 어노테이션으로 만들기

## [Model]
- 인터페이스를 사용하지 않고 자바 POJO 방식으로 메소드화할 예정임
  - model의 메소드와 view 파일이 매칭된다.
  - model의 메소드 갯수와 view파일의 갯수가 일치한다.

- return되는 값는 request를 전송할 jsp 파일명이 들어감
  - forward vs sendredirect 중에서 `_ok.jsp` 파일들은 sendredirect를 사용하게 된다.
    - 다른 화면을 보여줘야 할 내용이 있는 경우

### MemberModel


### MovierModel

### ReserveModel
#### 기능
- 영화목록
- 극장정보
- 날짜정보
- 시간정보
- 인원정보
- 예매정보

#### 영화목록, 극장정보
- 기능별 메소드 만들기
- request에 값 담아서 jsp파일로 보내기

```java
package com.sist.model;

import javax.servlet.http.HttpServletRequest;

public class ReservModel {
	public String movieList(HttpServletRequest request)
	{
		request.setAttribute("msg","예매 => 영화정보" );
		return "../reserve/movie.jsp";
	}
	public String theaterList(HttpServletRequest request)
	{
		request.setAttribute("msg","예매 => 극장정보" );
		return "../reserve/theater.jsp";
	}

}
```

## [Controller]
## RequestMapping

```

## Annotation
- 기능이 없다.
- 찾기만 가능하다.
  - TYPE : class를 찾는 경우 사용
  - PARAMETER: 매개변수 찾을 경우
  - CONSTRUCTOR: 생성자 찾는 경우
  - FIELD: 멤버변수 찾는 경우
  - method : 메소드 찾는 경우
- 어노테이션은 위치가 중요하다

```java
// 어노테이션의 위치

@Annotaion명 // TYPE
public class MovieModel
{
	@Annotaion명 // FIELD
	MovieDAO dao= new MovieDAO)();
	
	@Annotaion명 // CONSTRUCTOR
	public MovieModel(@Annotaion명 ==> PARAMETER int a)
	{
		
	}
	
	@Annotaion명 // METHOD
	public void display()
	{
		
	}
}
```

- aaa.do를 입력하면 aaa()를 찾는 클래스는 아래와 같은데, if문이 너무 길어져 좋지 않은 코딩이다.
   - 이 때, if문을 없앨 수 있는 기능이 바로 Annotaion이다.
```java
package com.sist.controller;
import java.util.*;

class A
{
	public void aaa()
	{
		System.out.println("A:aaa() Call...");
	}
	public void bbb()
	{
		System.out.println("B:bbb() Call...");
	}
	public void ccc()
	{
		System.out.println("C:ccc() Call...");
	}
}

public class MainClass {

	public static void main(String[] args) {
		Scanner scan= new Scanner(System.in);
		System.out.println("사이트 주소 입력:");
		String cmd=scan.next(); // getRequestURI()와 같은 역할을 담당하게 됨
		
		A a = new A();
		if(cmd.equals("aaa.do"))
		{
			a.aaa();
		}
		else if(cmd.equals("bbb.do"))
		{
			a.bbb();
		}
		else if (cmd.equals("ccc.do")) 
		{
			a.ccc();
		}

	}

}
```

- if문을 어노테이션으로 대체한 코드는 아래와 같다.

```java
package com.sist.controller;

import java.util.*;

import java.lang.reflect.*;

import java.io.File;
class A{
   @RequestMapping("aaa.do")
   public void aaa()
   {
      System.out.println("A:aaa() Cal...");
   }
   @RequestMapping("bbb.do")
   public void bbb()
   {
      System.out.println("B:bbb() Cal...");
   }
   @RequestMapping("ccc.do")
   public void ccc()
   {
      System.out.println("C:ccc() Cal...");
   }
}

public class MainClass {
   public static void main(String[] args) {
      Scanner s = new Scanner(System.in);
      System.out.println("사이트주소 입력 : ");
      String cmd=s.next();

      try {
         // 클래스의 모든 정보를 읽어온다.
         Class clsName=Class.forName("com.sist.controller.A");
         // 메모리 할당
         Object obj=clsName.newInstance();
         // A클래스가 가지고 있는 모든 메소드를 읽어 온다.
         Method[] methods=clsName.getDeclaredMethods();
         for(Method m:methods)
            
         {
            RequestMapping rm=m.getAnnotation(RequestMapping.class);
            
            if(cmd.equals(rm.value()))
            {
               m.invoke(obj, null);
               // 메소드 호출 (obj(A클래스) 가 가지고 있는 메소드를 호출한다)
               // null ==> 매개변수
            }
         }
      }catch (Exception e) {
      }
   }
}

```

## include하기?