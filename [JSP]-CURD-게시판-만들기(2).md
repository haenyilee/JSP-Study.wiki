# 영화 출력하기
## main.jsp에서 mode7 include
- 사용자가 요청할때마다 jsp파일을 변경해주는 역할 수행하므로, <br>
Controller역할을 수행한다고 볼 수 있다.

## movie폴더에 home.jsp생성

## movie-mapper.xml파일 생성하기

## config.xml에 생성된 매퍼 등록하기
```
<mapper resource="com/sist/dao/movie-mapper.xml"/>
```

## MovieVO, MovieDAO만들기