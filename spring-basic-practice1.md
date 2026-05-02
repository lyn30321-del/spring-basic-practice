

````md
# Spring Boot Web Basic Practice

Spring Boot를 사용하여 웹 애플리케이션의 기본 동작 구조를 실습하고,  
정적 컨텐츠, MVC, API 방식의 차이를 비교 정리한 프로젝트입니다.

---

## 개발 환경

- IDE: IntelliJ IDEA
- Build Tool: Gradle
- Java: 17
- Dependencies
  - Spring Web
  - Thymeleaf

---

## 1. 정적 컨텐츠 (Static Content)

- 위치: `resources/static`
- 특징: 서버 로직 없이 파일 그대로 반환

```html
<!-- static/index.html -->
Hello
<a href="/hello">hello</a>
````

`/index.html` 요청 시 해당 파일이 그대로 반환된다.

---

## 2. MVC + 템플릿 엔진

서버에서 데이터를 포함한 HTML을 생성하여 반환하는 방식이다.

### Controller

```java
@GetMapping("hello")
public String hello(Model model) {
    model.addAttribute("data", "hello!!");
    return "hello";
}
```

### View (Thymeleaf)

```html
<p th:text="'안녕하세요. ' + ${data}">기본 문구</p>
```

### 동작 흐름

클라이언트 요청 → Controller → Model 데이터 저장 → ViewResolver → templates/hello.html → HTML 반환

---

## 3. API 방식 (@ResponseBody)

View 없이 데이터를 직접 반환하는 방식이다.

### 문자열 반환

```java
@GetMapping("hello-string")
@ResponseBody
public String helloString(@RequestParam("name") String name) {
    return "hello " + name;
}
```

### 객체 반환 (JSON)

```java
@GetMapping("hello-api")
@ResponseBody
public Hello helloApi(@RequestParam("name") String name) {
    Hello hello = new Hello();
    hello.setName(name);
    return hello;
}
```

응답 예시:

```json
{
  "name": "spring"
}
```

### 내부 동작

* ViewResolver 사용하지 않음
* HttpMessageConverter가 동작
* 객체는 JSON으로 자동 변환됨 (Jackson)

---

## 전체 컨트롤러 코드

```java
@Controller
public class HelloController {

    @GetMapping("hello")
    public String hello(Model model) {
        model.addAttribute("data", "hello!!");
        return "hello";
    }

    @GetMapping("hello-mvc")
    public String helloMvc(@RequestParam("name") String name, Model model) {
        model.addAttribute("name", name);
        return "hello-template";
    }

    @GetMapping("hello-string")
    @ResponseBody
    public String helloString(@RequestParam("name") String name) {
        return "hello " + name;
    }

    @GetMapping("hello-api")
    @ResponseBody
    public Hello helloApi(@RequestParam("name") String name) {
        Hello hello = new Hello();
        hello.setName(name);
        return hello;
    }

    static class Hello {
        private String name;

        public String getName() { return name; }
        public void setName(String name) { this.name = name; }
    }
}
```

---

## 정리

| 방식     | 특징            |
| ------ | ------------- |
| Static | 파일 그대로 반환     |
| MVC    | HTML을 동적으로 생성 |
| API    | JSON 데이터 반환   |

---

## 실행 방법

```bash
./gradlew build
java -jar build/libs/*.jar
```

---

## 프로젝트 구조

```
src
 └ main
     ├ java
     │   └ controller
     │       └ HelloController.java
     └ resources
         ├ static
         │   └ index.html
         └ templates
             ├ hello.html
             └ hello-template.html
```

```

```

