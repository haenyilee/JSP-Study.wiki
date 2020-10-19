---
sort:
---

# MVC Final

# 코드 : https://github.com/haenyilee/JSP-Study/tree/master/20201014-MVC_Final

## [Controller]
> 모델을 찾고 뷰로 결과값을 전달한다.
- 최대한 Spring과 같이 작동하도록 모든 과정을 자동화할 것이다.
- Model에 있는 메소드를 찾기 위해서 Annotation을 사용한다.
  - **어노테이션을 사용하는 이유는?**
    - 자유롭다. 메소드명을 통일하지 않아도 구분명만 주면 찾을 수 있기 때문이다.
    - 결합도는 낮추고(loosely coupling , POJO방식의 클래스) 응집도는 높여 각 기능의 독립성을 강화하기 위함이다. 
  - **조건문을 사용하지 않는 이유는?**
    - 기능이 증가할수록 조건문의 코드량이 증가하여 유지보수에 불리하기 때문이다.

- Model을 등록은 외부파일에 별도로 존재해야 한다.
  - 그 파일이 바로 `application-context.xml`이다.

### [application-context.xml]
> model 패키지의 위치를 등록하기 위해 필요하다.
- `<component-scan base-pakage="com.sist.model"/>` : model 패키지의 메모리를 할당해주는 역할을 한다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans>
  <component-scan base-package="com.sist.model"/>
  <component-scan base-package="com.sist.model2"/>
</beans>
```



### [ComponentScan.java]
> model 패키지에 있는 모든 클래스명을 저장해서 ArrayList에 담기
- xml에 따로 모델 정보를 일일히 등록할 필요 없이, 자동으로 model 패키지 내의 파일명을 list로 저장할 수 있도록 하는 클래스이다.

- **File[] files = dir.listFiles()**
  - `File[] listFiles()` :  디렉토리의 파일목록(디렉토리 포함)을 File배열로 반환한다.
  - `String[] list()` : 디렉토리의 파일목록(디렉토리 포함)을 String배열로 반환한다.
  - `String[] list(FilenameFilter filter)` :  FilenameFilter인스턴스에 구현된 조건에 맞는 파일을 String배열로 반환한다.

- 패키지 안에는 `.java` 확장자만 읽어와야 한다.
 

```jsp
package com.sist.controller;

import java.util.*;
import java.io.*;
public class ComponentScan {
	public List<String> fileConfig(String pack,String path)
	{
		List<String> list = new ArrayList<String>();
		
		try 
		{
			path=path+"\\"+pack.replace(".","\\");
			File dir = new File(path);
			File[] files = dir.listFiles();
			for(File f:files)
			{
				String name=f.getName();
				String ext=name.substring(name.lastIndexOf(".")+1);
				if(ext.equals("java")) //확장자가 자바 파일만 가지고 들어온다.
				{
					String s=pack+"."+name.substring(0,name.lastIndexOf("."));
					list.add(s);
				}
			}	
		}catch (Exception e) {}
		return list;
	}
}
```





### [DispatcherServlet.java]
- Servlet Container에서 HTTP프로토콜을 통해 들어오는 모든 요청을 프레젠테이션 계층의 제일앞에 둬서 중앙집중식으로 처리해주는 프론트 컨트롤러(Front Controller)이다.
  - Front Controller는 주로 서블릿 컨테이너의 제일 앞에서 서버로 들어오는 클라이언트의 모든 요청을 받아서 처리해주는 컨트롤러인데, MVC 구조에서 함께 사용되는 패턴이다.


- **DispatcherServlet의 등장 배경**
  - DispatcherServlet이 등장함에 따라 web.xml의 역할의 축소가 가능해졌다.
  - 기존에는 모든 서블릿에 대해 URL 매핑을 활용하기 위해서 web.xml에 일일히 등록해주어야 했지만, dispatcher-servlet이 해당 어플리케이션으로 들어오는 모든 요청을 핸들링해주면서 web.xml의 역할이 축소되었다. 




#### **`init`**
> 사용자가 요청값과 Model, View를 매칭해주는 역할을 한다.

- `getInitParameter()`는 미리 web.xml에 지정해둔 파라미터의 값을 얻어온다. 
  - 수시로 변경/추가되는 웹프로젝트의 경로는 web.xml에 등록해두고 값을 가져오는 것이 좋다. 
  - xmlPath : contextConfigLocation에는 application-context.xml경로가 등록되어 있다. 
  - path : path에는 src의 경로가 등록되어 있다. 

- `DocumentBuilderFactory`는 new로 선언하지 않고 instance로 선언한다.
  - 생성자 관리 때문이다. 

- `newDocumentBuilder()`는 파서기를 생성한다. 

- `Document doc=db.parse(new File(xmlPath));` : doc에 application-context.xml 내용을 담는다.

- `Element root=doc.getDocumentElement();` : application-context.xml의 태그별로 내용을 담는다.

- `NodeList list=root.getElementsByTagName("component-scan");` : application-context.xml의 component-scan 태그의 값을 읽는다.
  - component-scan 태그에는 model 패키 지명이 등록되어 있다.

- `ComponentScan com=new ComponentScan();` : ComponentScan 클래스를 호출한다.
  - ComponentScan클래스에서는 model 패키지 내의 파일명을 list로 저장해두었다. 

- `for(int i=0;i<list.getLength();i++)` : ComponentScan에 등록된 model 패키지의 갯수만큼 for문을 돌린다.

  - `Element cs=(Element)list.item(i);` : cs에는 각 model패키지가 하나씩 저장된다.

  - `String pack=cs.getAttribute("base-package");` : base-package= 뒤에 나오는 model 패키지명이 pack이라는 변수에 저장된다. 

  - `List<String> cList=com.fileConfig(pack, path);` : fileConfig() 함수에 model 패키지명(pack)과 src경로(path)를 매개변수로 넘겨주면 패키지내의 model클래스명이 cList에 담긴다. 

  - clsList에 model클래스명을 add한다. 



#### **`service`**
> 사용자의 요청 결과값을 View로 전달하는 역할을 한다.


```tip
**실행순서**
- cmd에 사용자 요청 uri를 받아서 리퀘스트 매핑의 value값과 일치하는지 확인한다.
```


- 톰캣에 의해 호출되어 쓰레드로 제작된다.
- Controller는 한 개이다. 
  - 기능마다 공유해서 사용한다.
  - XML이 문서형 데이터베이스이기 때문에 고정시킬 내용은 XML로 주고 받는 것이 유지보수에 편하다. 



- `Class.forName` : 클래스의 이름만 가지고 메모리를 할당하는 것을 'reflection'이라고 한다.
- `Object obj=clsName.newInstance()`는 `MainModel m = new MainModel();`과 같은 코딩이다.
  - 명시되어 있진 않지만 모든 클래스는 Object를 상속받고 있기 때문에 각기 다른 클래스를 한꺼번에 Object로 받을 수 있다.

- `invoke()` : 메소드 이름 모르면 다 invoke로 호출하면 된다. 
  - obj 가 가지고 있는 m이라는 메소드를 호출한다.
    - obj는 MainModel이다.
  - request가 매개변수가 된다. 

- cList 는 패키지 한 개에 해당하는 것을, clsList는 전체 패키지에 대한 것을 모은 것이다.
- componentscan : 패키지만 읽기?


- cmd와 rm이 일치하면, sendredirect와 forward 둘 중 하나를 전송한다.
  - forward는 request를 전송하고, sendredirect는 전송하지 않을 때 사용한다.

```TIP
- response의 두 가지 기능은 1) html 보내기 , 2) 쿠키 저장하기? 인데 둘을 동시에 시행할 수 없다. 
- 비동기화여야 여러값을 주고받을 수 있는데, 이때 사용하는 것이 AJAX이다.
```


### [web.xml]
> 경로를 저장해둔다.

- `application-context.xml`과 `src`의 경로를 등록한다.

- **web.xml 추가하는 법**
- 처음 프로젝트 생성할 때 만들 수 있지만, 이미 프로젝트가 생성되었다면 아래 경로로 web.xml 파일을 추가할 수 있다.
- `JAVA EE Tools - Generate Deployment Descriptor Stub` > `DispatcherServlet`경로 저장 > `application-context.xml`경로 저장 > `src` 경로 저장

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://java.sun.com/xml/ns/javaee" xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd" id="WebApp_ID" version="3.0">
  <display-name>OnLineStudy18_MVCFinal</display-name>
  <servlet>
    <servlet-name>dispatcher</servlet-name>
    <servlet-class>com.sist.controller.DispatcherServlet</servlet-class>
    <init-param>
      <param-name>contextConfigLocation</param-name>
      <param-value>C:\Users\채제분\git\online\OnLineStudy18_MVCFinal\WebContent\WEB-INF\application-context.xml</param-value>
    </init-param>
    <init-param>
      <param-name>path</param-name>
      <param-value>C:\Users\채제분\git\online\OnLineStudy18_MVCFinal\src</param-value>
    </init-param>
  </servlet>
  <servlet-mapping>
    <servlet-name>dispatcher</servlet-name>
    <url-pattern>*.do</url-pattern>
  </servlet-mapping>
  <welcome-file-list>
    <welcome-file>index.html</welcome-file>
    <welcome-file>index.htm</welcome-file>
    <welcome-file>index.jsp</welcome-file>
    <welcome-file>default.html</welcome-file>
    <welcome-file>default.htm</welcome-file>
    <welcome-file>default.jsp</welcome-file>
  </welcome-file-list>
</web-app>
```



### [RequestMapping] 어노테이션



## controller jar파일로 만들어서 Export하기



## [Model]
> 요청 처리 결과값을 가지고 오는 역할을 한다.


### [MainModel]

## [Mode2]
> Reserve , MyPage 기능의 Model이다.

- 패키지는 application-context.xml에 등록해야 한다. 

### [ReserveModel]
### [MyPageModel]



## [DAO]

## [Mapper]

## [View]
> 요청 결과값을 받아서 출력하는 역할을 한다.