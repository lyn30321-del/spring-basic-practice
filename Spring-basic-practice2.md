Spring 회원 관리 프로젝트

스프링 MVC 구조와 회원 관리 기능을 학습하기 위해 만든 프로젝트입니다.

구현 기능

* 홈 화면 이동
* 회원 등록
* 회원 조회
* H2 Database 연동
* JdbcTemplate / JPA 학습

---

[ 홈 화면 ]

루트 경로("/") 요청 시 홈 화면으로 이동하도록 구현했습니다.

```java
@Controller
public class HomeController {

    @GetMapping("/")
    public String home() {
        return "home";
    }
}
```

스프링에서는 컨트롤러가 정적 리소스보다 우선적으로 동작합니다.

---

[ 회원 등록 기능 ]

회원 등록 페이지로 이동하는 기능입니다.

```java
@GetMapping("/members/new")
public String createForm() {
    return "members/createMemberForm";
}
```

사용자가 입력한 값을 Form 객체로 전달받아 회원을 생성합니다.

```java
@PostMapping("/members/new")
public String create(MemberForm form) {

    Member member = new Member();
    member.setName(form.getName());

    memberService.join(member);

    return "redirect:/";
}
```

---

[ 회원 조회 기능 ]

저장된 회원 목록을 조회하는 기능입니다.

```java
@GetMapping("/members")
public String list(Model model) {

    List<Member> members = memberService.findMembers();

    model.addAttribute("members", members);

    return "members/memberList";
}
```

---

[ 학습 내용 ]

1. JDBC

* SQL을 직접 작성해야 함
* 반복 코드가 많음
* DB 동작 원리 이해에 중요함

2. JdbcTemplate

* 반복 코드 감소
* Connection 관리 자동화
* SQL은 직접 작성

3. JPA

* 객체 중심 개발 가능
* SQL 자동 생성
* 생산성 향상

4. Spring Data JPA

* CRUD 자동 제공
* Repository 구현 클래스 없이 개발 가능
* 메서드 이름 기반 조회 가능

---

[ 테스트 ]

@SpringBootTest

* 스프링 컨테이너 전체를 실행하여 테스트

@Transactional

* 테스트 종료 후 자동 Rollback
* 테스트 데이터가 유지되지 않음

---
