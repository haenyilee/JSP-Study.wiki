---
sort:
---

# MVC Final

## [Controller]
> 모델을 찾고 뷰로 결과값을 전달한다.
- Model에 있는 메소드를 찾기 위해서 Annotation을 사용한다.
  - **어노테이션을 사용하는 이유는?**
    - 자유롭다. 메소드명을 통일하지 않아도 구분명만 주면 찾을 수 있기 때문이다.
    - 결합도는 낮추고(loosely coupling , POJO방식의 클래스) 응집도는 높여 각 기능의 독립성을 강화하기 위함이다. 
  - **조건문을 사용하지 않는 이유는?**
    - 기능이 증가할수록 조건문의 코드량이 증가하여 유지보수에 불리하기 때문이다.

- Model을 등록은 외부파일에 별도로 존재해야 한다.
  - 그 파일이 바로 `application-context.xml`이다.

### [application-context.xml]

- 메모리 할당 : `<component-scan base-pakage="com.sist.model"/>`
  - 패키지 단위로 읽기


### [DispatcherServlet.java]
#### `init` : 사용자가 요청값과 Model, View를 매칭해주는 역할을 한다.
#### `service` : 사용자의 요청 결과값을 View로 전달하는 역할을 한다.
- 톰캣에 의해 호출되어 쓰레드로 제작된다.

## [Model]
> 요청 처리 결과값을 가지고 오는 역할을 한다.

## [DAO]

## [Mapper]

## [View]
> 요청 결과값을 받아서 출력하는 역할을 한다.