- 톰캣이 번역하는 .class 파일 위치
servercore > tmp1 > work > catalina > 


## [Model]
- 인터페이스를 사용하지 않고 자바 POJO 방식으로 메소드화할 예정임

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