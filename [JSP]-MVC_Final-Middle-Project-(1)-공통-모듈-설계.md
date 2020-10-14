---
sort:
--- 

# MVC Middle Project (1) 공통 모듈 설계

### [web.xml]
- 톰캣이 찾을 수 있도록 
  - `<param-name>`은 컨트롤러에서 설정했던 값과 일치해야 컨트롤러가 xml을 읽어갈 수 있다. 

### [app.xml]
- 패키지 등록


## [Controller]
- 미리 만들어둔 jar 파일을 추가하면 된다. 


## [Model]

## [View]

### [main.jsp]
- 템플릿 적용 및 수정
  - 템플릿 주소 : https://www.w3schools.com/bootstrap/tryit.asp?filename=trybs_theme_company_complete_animation
- 부분별로 include하기 위해서는 개별 jsp파일을 만들어 줘야한다.
  - 기존 템플릿을 분해한 뒤, 조립하여 사용하는 것과 같다.

- 조립할때는 include 액션태그를 사용한다. : `<jsp:include page="../main/footer.jsp"></jsp:include>`

### [home.jsp]

### [header.jsp]


## [footer.jsp]


## [DAO]
### [CreateSqlsessionFactory]
-ssf의 getter 생성하기

### [Config.xml]
### [db.properties]

## [mapper]

