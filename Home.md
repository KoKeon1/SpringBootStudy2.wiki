## Annotation을 이용한 클라이언트 서버로부터 전달받은 파라미터 처리방식 2가지
1.@requestparam : get 또는 post 방식으로 넘어온 ID=Value 형태의 파라미터를 처리할때 사용
- 예시 /gun/id="1234"
```java
@RequestMapping("/gun")
public void test(@RequestParam("id") String id){
   ...
}
```



추가로 null값이 넘어왔을 경우를 대비하여 디폴트값을 줄 수 있다. 
```java
@RequestMapping("/gun")
public void test(@RequestParam(value = "id", required=false, defaultValue="") String id){
   ...
}
```
#
#
2.@pathvariable : get 방식으로 넘어온 특정 경로를 파라미터로 사용(Rest 요청에 주로 사용)
- 예시 /gun/1234
```java
@RequestMapping("/gun/{id}")
public void test(@pathvariable("id") String id){
   ...
}
```