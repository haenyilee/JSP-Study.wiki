1. 패키지, 폴더 제작
2. Model Interface제작
- 클래스 유형이 다르면 조건문으로 제작하면 되지만, 모든 클래스 유형이 동일하면 interface로 제작한다.
- 클래스를 모아서 한 번에 관리할 때 사용한다.

3. Model.java class제작
- add Model하면 아래 코딩과 같이 Model 인터페이스가 오버라이딩 됨
```java
package com.sist.model;

import javax.servlet.http.HttpServletRequest;

public class ListModel implements Model {

	@Override
	public String execute(HttpServletRequest request) {
		// TODO Auto-generated method stub
		return null;
	}

}
```

4. jsp파일 제작
- model과 매칭되어야 한다.
 