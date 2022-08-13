# Annotation을 이용한 클라이언트 서버로부터 전달받은 파라미터 처리방식 2가지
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



-------------------------------------------------------------
# Command 객체를 이용한 처리방법
1. 넘어온 파라미터를 RequestParam으로 처리하기에는 코드가 길어지고 가독성이 떨어져 나오게 된 방법이 Command 객체사용 방식
- 필요조건 : post전송방식 / key값과 동일한 이름을 소유한 자바클래스 / 동일한 이름의 속성에 대한 setter메소드

- Command 객체용 클래스 (보통 DTO를 많이 사용)
```java
@Getter @Setter
public class Person {
    public int age;
    public String name;
    public String sex;

    public void person(){
    }
    public String info(){
        String result = "age : "+ this.age + " name : " + this.name + " sex : " + this.sex;
        return result;
    }
}
```


- post방식으로 파라미터 받아 처리하는 부분
```java
@PostMapping("/commandtest")
    public String testperson( Person person){
        return person.info();
    }
```



- Postman 출력 결과
<img width="1251" alt="image" src="https://user-images.githubusercontent.com/109401939/184478472-b2ec341d-9b58-4d6b-9ad6-fa7e7ada3ebe.png">
