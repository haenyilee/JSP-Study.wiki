## web.xml
- 톰캣이 읽어가는 부분이다. 
- Servlet(= Controller)을 등록할 때 사용한다.


#### web.xml없이 코딩하려면?
- controller.java(Servlet)에 어노테이션 등록하기 : `@WebServelt("*.do")`
- 하지만 이는 스프링에 없기 때문에 web.xml을 제작하는 방식이 더 스프링에 적합하다.
```java
@WebServlet("*.do")
public class Controller extends HttpServlet {
	private static final long serialVersionUID = 1L;

	@Override
	protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		
	}

	@Override
	public void init(ServletConfig config) throws ServletException {
		
	}    
```


## controller.java (Servlet)
- [Soure] - [Override/Implement Methods]
- [HttpServlet] - service() 체크
- [GenericServelt] - init() 체크


#### mapper.xml 대신 Mapper.java(interface)에서 어노테이션 사용하기
- 참고 : [MyBatis Mapper 인터페이스](https://bigstupid.tistory.com/23)
- 어노테이션은 if문 추가라고 생각할 수 있다. 
```java
package com.sist.dao;

import org.apache.ibatis.annotations.Select;
import java.util.*;
import com.sist.dao.*;

public interface Mapper {
	@Select("SELECT * FROM emp")
	public List<RecipeVO> listAllData();

}
```

## Model.java (Interface)

- 인터페이스 : 클래스에 공통되는 부분을 하나로 묶어 서로 다른 클래스를 연결하는 것이다. 
- 일반 변수를 묶을 때는 배열을 사용한다.

#### 인터페이스
```JAVA
class A implements I
```
- `A a=new A();`도 가능하고 `I i=new A();`도 가능하다.
- 관련된 여러 개 클래스를 통합할 때 필요한 것이 인터페이스이다. 
- 기능은 없지만 설정만 해주기 때문에 리모콘에 비유된다. 
- 인터페이스의 단점은 기능 추가가 어렵다는 점이다. 
  - 그래서 스프링의 POJO (Adapter패턴)을 사용하게 된다. 
  - 참고 : [[구조패턴] Adapter Pattern](https://readystory.tistory.com/125)

## Controller.java (Servlet)
- import 추가
```java
import java.util.*;
import com.sist.model.*;
```

#### Model과 View 매칭시키기
- 예를 들어 `ListModel.java`와 `list.jsp`를 매칭시키는 클래스를 제작하는 과정이다.
- 전송과정
  - 클라이언트 : request요청
  - Controller : request 전달
  - Model (↔ DAO) : 결과값을 request에 담음
  - Controller : request 결과값
  - JSP : request 출력