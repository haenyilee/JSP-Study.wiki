---
---

# Controller jar파일로 제작하기


## MVC패턴과 게시판 순서
- 웹컨테이너에서 디스패쳐 서블릿으로 해당정보를 요청합니다. 
- web.xml에서 DispatcherServlet 설정을 하고 URL 매핑을 합니다. 

## ComponentScan
- Configuration 파싱
  - ConfigurationClassParser 가 Configuration 클래스를 파싱한다.

- ComponentScan 설정 내역 파싱
- Class 로딩
- 빈 정의 설정
- 빈 생성 & 주입


## RequestMapping

## DispatcherServlet