---
sort: 1
---

# Mybatis에서 JOIN 활용하기
> EmpVO와 DeptVO의 JOIN하여 데이터를 불러오기

## [Controller]
- Controller.jar파일로 대체한다.

## [VO]

### [EmpVO,DeptVO.java]


- EmpVO, DeptVO 제작
- EmpVO 클래스안에 DeptVO를 변수로 잡고 getter/setter 만들기

```java
private DeptVO dvo=new DeptVO();
	
	
	public DeptVO getDvo() {
		return dvo;
	}
	public void setDvo(DeptVO dvo) {
		this.dvo = dvo;
	}
```

## [Config.xml]
- VO, mapper에 EmpVO, DeptVO, emp-mapper 등록하기

## [mapper]

- EmpVO, DeptVO 의 변수들을 일일히 넣어줘야 함
  - `property="empno"` 는 `setEmpno()`와 같은 기능을 한다.
  - `<result property="dvo.dname" column="dvo.dname"/>`는 `getDvo().vo.setEmpno(rs.getInt("empno"))`와 같다.
```xml
	<resultMap type="EmpVO" id="emplist">
		<result property="empno" column="empno"/>
		<result property="ename" column="ename"/>
		<result property="job" column="job"/>
		<result property="hiredate" column="hiredate"/>
		<result property="sal" column="sal"/>
		<result property="dvo.dname" column="dvo.dname"/>
		<result property="dvo.loc" column="dvo.loc"/>
	</resultMap>
```

- 쿼리 문장을 작성한다.
  - `resultMap` : 테이블간의 관계가 1:N인 경우에 사용한다.

```xml
	<select id="empDeptJoinData" resultMap="empList">
		SELECT empno,ename,job,hiredate,sal,dname,loc
		FROM emp,dept
		WHERE emp.deptno=dept.deptno
	</select>
```

## [DAO]

### [CreateSqlSessionFactory.java]

- DB연결과정을 모듈화한 것이다.

## [Model]

- dao 패키지 import하기

## [View]

### [emp.jsp]

- JSTL core태그 taglib 작성하기

```jsp
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>
```

- 값 가져오기
  - `<td>${vo.job }</td>` : 일반 데이터
  - `<td>${vo.dvo.dname }</td>` : join된 데이터
  - `{empno}`는 `getEmpno()`와 같다.


## 실행
- emp.jsp 실행 후, 확장자 `.do`로 변경하기
- url : [http://localhost/20201014-MVC-MiddleProject/emp/emp.jsp](http://localhost/20201014-MVC-MiddleProject/emp/emp.jsp)