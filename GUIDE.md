# 스프링부트 인증/인가 1부 (1강 ~ 17강) 따라하기 가이드

- 원문: https://www.slog.gg/p/14181 (1부 : API KEY)
- 강사 레포(정답 비교용): https://github.com/jhs512/p-14181-2 — 태그 `001`, `002`, `004` … `015`
- 최종 목표: **글 작성(`POST /api/v1/posts`) 시 `apiKey` 쿼리 파라미터로 작성자를 인증**한다.

커밋 이름은 강사 레포의 태그 이름과 같게 맞췄습니다(강의 번호 기준). 그래서 3·8·12·13·16·17강처럼
코드 변경이 없는 강의는 커밋이 없고, 한 강의에 커밋이 여러 개면 `006-2`처럼 붙습니다.

| 커밋 | 강의 | 한 줄 요약 |
|---|---|---|
| 001 | 1강 | 스프링부트 프로젝트 생성 |
| 002 | 2강 | 기반 프로젝트(p-14172-2 `068`)의 글/댓글 REST API 가져오기 |
| — | 3강 | (git 이력 정리법, 코드 변경 없음) |
| 004 | 4강 | `Member` 엔티티 + 샘플 회원 5명 |
| 005 | 5강 | 글/댓글에 작성자(`author`) 연관관계 추가 |
| 006 | 6강 | `PostDto`에 `authorId`, `authorName` |
| 006-2 | 6강 | `PostCommentDto`에 `authorId`, `authorName`, `postId` |
| 007 | 7강 | 바뀐 DTO 스펙을 테스트에 반영 |
| — | 8강 | (DTO 최소공개원칙, 코드 변경 없음) |
| 009 | 9강 | 글 작성 시 `username` 파라미터로 작성자 지정 |
| 009-2 | 9강 | `ConstraintViolationException` 응답 처리 |
| 010 | 10강 | `password`까지 받아 사칭 방지 |
| 011 | 11강 | `ServiceException`(resultCode + msg) 도입 |
| 011-2 | 11강 | `GlobalExceptionHandler`에서 `ServiceException` 처리 |
| 011-3 | 11강 | `HttpServletResponse`로 응답코드를 resultCode에 맞춤 |
| — | 12·13강 | (정리 강의) |
| 014 | 14강 | 회원에 `apiKey` 추가, `username`/`apiKey` 유니크 |
| 015 | 15강 | **글 작성 인증을 `apiKey`로 변경** |
| — | 16·17강 | (apiKey 방식의 한계, 코드 변경 없음) |

각 단계가 끝나면 **`./gradlew test`가 통과하는지 확인한 뒤** 커밋하세요.
내 코드가 강사 코드와 같은지 보려면 언제든지 아래처럼 비교할 수 있습니다.

```bash
git fetch https://github.com/jhs512/p-14181-2 refs/tags/015:refs/ref/015
git diff HEAD refs/ref/015     # 아무것도 안 나오면 완전히 같음
```

---

## 0. 준비물

- JDK 25 (배포판 무관). Gradle toolchain이 자동으로 찾습니다. (IntelliJ로 받은 JDK는 `~/.jdks`에 있음)
- Git, (선택) IntelliJ, Postman

---

## 001 — 1강, 프로젝트 세팅

**하는 일**: https://start.spring.io 에서 프로젝트 생성

- Project: Gradle - Kotlin / Language: Java / Spring Boot: 4.2.0
- Group: `com` / Artifact: `back` / Java: 25
- Dependencies: Spring Web, Lombok, Spring Boot DevTools

생성된 `build.gradle.kts`의 dependencies가 아래와 같으면 됩니다.

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-webmvc")
    compileOnly("org.projectlombok:lombok")
    developmentOnly("org.springframework.boot:spring-boot-devtools")
    annotationProcessor("org.projectlombok:lombok")
    testImplementation("org.springframework.boot:spring-boot-starter-webmvc-test")
    testCompileOnly("org.projectlombok:lombok")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
    testAnnotationProcessor("org.projectlombok:lombok")
}
```

압축을 풀어 프로젝트 폴더에 넣고:

```bash
./gradlew compileJava        # BUILD SUCCESSFUL 확인
git add .
git commit -m "001"
```

---

## 002 — 2강, 기반 프로젝트에서 가져오기

**하는 일**: 이전 강의(REST API, p-14172-2)의 `068` 태그 코드를 통째로 가져옵니다.
글(Post)/댓글(PostComment) CRUD API, `RsData`, `GlobalExceptionHandler`, `BaseInitData`, 테스트가 들어옵니다.

```bash
git remote add base https://github.com/jhs512/p-14172-2
git checkout -b temp
git fetch --no-tags base refs/tags/068
git merge --no-edit --allow-unrelated-histories FETCH_HEAD   # 충돌 6개 발생 (정상)

# 충돌 해결
git checkout HEAD -- gradle/wrapper gradlew gradlew.bat      # 1강의 Gradle Wrapper 유지
git checkout --theirs -- .gitignore build.gradle.kts
git checkout --theirs -- src/main/resources/application.yaml
git checkout --theirs -- src/main/java/com/back/BackApplication.java
git rm -- src/test/java/com/back/BackApplicationTests.java   # 초기 테스트 정리
# 1강에서 db_dev.mv.db 파일이 커밋되어 있었다면: git rm -- db_dev.mv.db
```

`build.gradle.kts`를 열어 두 군데를 고칩니다.

```kotlin
id("org.springframework.boot") version "4.2.0"   // 4.1.2 → 4.2.0
description = "p-14181-2"                         // p-14172-1 → p-14181-2
```

```bash
./gradlew test               # BUILD SUCCESSFUL 확인
git add .
git commit -m "fix"
git checkout main
git merge --squash temp      # temp의 이력을 하나로 합쳐서
git add .
git commit -m "002"          # 002 하나로 커밋
git branch -D temp
git remote remove base
```

> Windows 팁: `git update-index --chmod=+x gradlew` 를 한 번 해 두면 리눅스/맥에서도 실행 권한이 유지됩니다.

**3강**은 `--squash` 없이 병합해 버렸을 때 이력을 지우는 방법(원격 저장소 재생성 / 강사 코드에서 시작)입니다. 코드 변경은 없습니다.

---

## 004 — 4강, 회원(Member) 만들기 + 샘플 회원 5명

**개념**
- 로그인 = 신분증 발급 / 인증 = 신분증으로 "누구인지" 확인 / 인가 = 신분증으로 "무엇을 할 수 있는지" 확인
- 인증·인가를 하려면 회원이 필요 → 회원 테이블 → `Member` 엔티티

**새 파일** `src/main/java/com/back/domain/member/member/entity/Member.java`

```java
@Entity
@Getter
@NoArgsConstructor
public class Member extends BaseEntity {
    private String username;
    private String password;
    private String nickname;

    public Member(String username, String password, String nickname) {
        this.username = username;
        this.password = password;
        this.nickname = nickname;
    }
}
```

**새 파일** `.../member/member/repository/MemberRepository.java`

```java
public interface MemberRepository extends JpaRepository<Member, Integer> {
}
```

**새 파일** `.../member/member/service/MemberService.java`

```java
@Service
@RequiredArgsConstructor
public class MemberService {
    private final MemberRepository memberRepository;

    public long count() {
        return memberRepository.count();
    }

    public Member join(String username, String password, String nickname) {
        Member member = new Member(username, password, nickname);
        return memberRepository.save(member);
    }
}
```

**수정** `global/initData/BaseInitData.java` — `MemberService` 주입, 회원 생성을 `work1`, 기존 글 생성을 `work2`로, 빈 `work3` 추가

```java
private final MemberService memberService;

@Bean
ApplicationRunner baseInitDataApplicationRunner() {
    return args -> {
        self.work1();
        self.work2();
        self.work3();
    };
}

@Transactional
public void work1() {
    if (memberService.count() > 0) return;

    memberService.join("system", "1234", "시스템"); // 이것의 용도는 추후에 설명
    memberService.join("admin", "1234", "관리자");
    memberService.join("user1", "1234", "유저1");
    memberService.join("user2", "1234", "유저2");
    memberService.join("user3", "1234", "유저3");
}

@Transactional
public void work2() {
    if (postService.count() > 0) return;
    ... (기존 글/댓글 생성 코드)
}

@Transactional
public void work3() {
}
```

> 주의: 아직 username 중복 체크는 없습니다(14강에서 유니크 제약 추가).

```bash
./gradlew test && git add . && git commit -m "004"
```

---

## 005 — 5강, 글과 댓글에 작성자 지정

**하는 일**: `Post`, `PostComment`에 `author`(Member) 연관관계를 처음부터 `@ManyToOne(fetch = LAZY)`로 추가.
컨트롤러에서는 아직 인증이 없으니 **임시로 user1**을 작성자로 씁니다.

`MemberRepository` / `MemberService`

```java
Optional<Member> findByUsername(String username);          // Repository

public Optional<Member> findByUsername(String username) {  // Service
    return memberRepository.findByUsername(username);
}
```

`Post.java`

```java
@ManyToOne(fetch = LAZY)
private Member author;

public Post(Member author, String title, String content) {
    this.author = author;
    this.title = title;
    this.content = content;
}

public PostComment addComment(Member author, String content) {
    PostComment postComment = new PostComment(author, this, content);
    ...
}
```

`PostComment.java`

```java
@ManyToOne(fetch = LAZY)
private Member author;

public PostComment(Member author, Post post, String content) {
    this.author = author;
    ...
}
```

`PostService.java`

```java
public Post write(Member author, String title, String content) {
    Post post = new Post(author, title, content);
    return postRepository.save(post);
}

public PostComment writeComment(Member author, Post post, String content) {
    return post.addComment(author, content);
}
```

`ApiV1PostController` / `ApiV1PostCommentController` — `MemberService` 주입 후

```java
Member actor = memberService.findByUsername("user1").get(); // 임시로 작성자를 user1로 지정
Post post = postService.write(actor, reqBody.title, reqBody.content);
// 댓글: postService.writeComment(actor, post, reqBody.content);
```

`BaseInitData.work2()` — 샘플 글/댓글에 작성자 배분

```java
Member memberUser1 = memberService.findByUsername("user1").get();
Member memberUser2 = memberService.findByUsername("user2").get();
Member memberUser3 = memberService.findByUsername("user3").get();

Post post1 = postService.write(memberUser1, "제목 1", "내용 1");
Post post2 = postService.write(memberUser1, "제목 2", "내용 2");
Post post3 = postService.write(memberUser2, "제목 3", "내용 3");

post1.addComment(memberUser1, "댓글 1-1");
post1.addComment(memberUser1, "댓글 1-2");
post1.addComment(memberUser2, "댓글 1-3");
post2.addComment(memberUser3, "댓글 2-1");
post2.addComment(memberUser3, "댓글 2-2");
```

> 기존 `db_dev.mv.db`가 있으면 컬럼이 추가되면서 기존 데이터의 author가 null일 수 있습니다. 앱 실행 전 `db_dev.*` 파일을 지우세요.

```bash
./gradlew test && git add . && git commit -m "005"
```

---

## 006 / 006-2 — 6강, DTO에 작성자 정보 추가

**006** — `Member`에 표시용 이름 getter, `PostDto`에 필드 2개

```java
// Member.java
public String getName() {
    return nickname;
}
```

```java
// PostDto.java (record 필드와 생성자 매핑 둘 다 추가)
int authorId,
String authorName,
...
post.getAuthor().getId(),
post.getAuthor().getName(),
```

```bash
./gradlew test && git add . && git commit -m "006"
```

**006-2** — `PostCommentDto`

```java
int authorId,
String authorName,
int postId,
...
postComment.getAuthor().getId(),
postComment.getAuthor().getName(),
postComment.getPost().getId(),
```

```bash
./gradlew test && git add . && git commit -m "006-2"
```

> Postman 컬렉션: 원문 6강의 JSON을 Import 하세요. 컬렉션 변수 `baseURL`, `apiKey`가 들어 있습니다.

---

## 007 — 7강, DTO 스펙 변경을 테스트에 반영

DTO가 바뀌었으니 테스트도 새 필드를 검증해야 합니다.

`ApiV1PostControllerTest` — 작성/단건/목록 3곳에 추가 (`$.data.` / `$.` / `$[%d].` 접두어만 다름)

```java
.andExpect(jsonPath("$.data.authorId").value(post.getAuthor().getId()))
.andExpect(jsonPath("$.data.authorName").value(post.getAuthor().getName()))
```

`ApiV1PostCommentControllerTest` — 단건/목록/작성 3곳에 추가

```java
.andExpect(jsonPath("$.authorId").value(postComment.getAuthor().getId()))
.andExpect(jsonPath("$.authorName").value(postComment.getAuthor().getName()))
.andExpect(jsonPath("$.postId").value(postComment.getPost().getId()))
```

```bash
./gradlew test && git add . && git commit -m "007"
```

**8강**: DTO에는 꼭 필요한 데이터만(최소공개원칙). `author` 객체·`post` 객체를 통째로 넣지 말고 `authorId`, `authorName`, `postId`만 넣는 이유. 코드 변경 없음.

---

## 009 / 009-2 — 9강, username 파라미터로 작성자 지정

**009** — `ApiV1PostController`

```java
@RestController
@Validated                       // ← 메서드 파라미터(@NotBlank 등) 검증 활성화
@RequestMapping("/api/v1/posts")
...
public RsData<PostDto> write(
        @RequestBody @Valid PostWriteReqBody reqBody,
        @NotBlank @Size(min = 2, max = 30) String username
) {
    Member actor = memberService.findByUsername(username).get();
    ...
```

테스트: `post("/api/v1/posts")` → `post("/api/v1/posts?username=user1")`

```bash
./gradlew test && git add . && git commit -m "009"
```

**009-2** — `@Validated` 파라미터 검증 실패 시 `ConstraintViolationException`이 나므로 `GlobalExceptionHandler`에 처리 추가

```java
@ExceptionHandler(ConstraintViolationException.class)
public ResponseEntity<RsData<Void>> handle(ConstraintViolationException ex) {
    String message = ex.getConstraintViolations()
            .stream()
            .map(violation -> {
                String field = violation.getPropertyPath().toString().split("\\.", 2)[1];
                String[] messageTemplateBits = violation.getMessageTemplate()
                        .split("\\.");
                String code = messageTemplateBits[messageTemplateBits.length - 2];
                String _message = violation.getMessage();

                return "%s-%s-%s".formatted(field, code, _message);
            })
            .sorted(Comparator.comparing(String::toString))
            .collect(Collectors.joining("\n"));

    return new ResponseEntity<>(
            new RsData<>("400-1", message),
            BAD_REQUEST
    );
}
```

(import: `jakarta.validation.ConstraintViolationException`, `java.util.Comparator`)

```bash
./gradlew test && git add . && git commit -m "009-2"
```

**문제**: user2가 `username=user1`을 보내면 user1인 척(사칭)할 수 있다.

---

## 010 — 10강, 비밀번호까지 받아서 사칭 방지

```java
public RsData<PostDto> write(
        @RequestBody @Valid PostWriteReqBody reqBody,
        @NotBlank @Size(min = 2, max = 30) String username,
        @NotBlank @Size(min = 2, max = 30) String password
) {
    Member actor = memberService.findByUsername(username).get();
    if (!actor.getPassword().equals(password)) throw new IllegalArgumentException("비밀번호가 일치하지 않습니다.");
    ...
```

테스트: `post("/api/v1/posts?username=user1&password=1234")`

```bash
./gradlew test && git add . && git commit -m "010"
```

**남은 문제**: ① 오류 응답 양식이 제각각 ② 매 요청에 username/password 포함 ③ 클라이언트에 username/password 저장

---

## 011 / 011-2 / 011-3 — 11강, 오류 응답 통일

**011** — 새 파일 `global/exception/ServiceException.java`

```java
public class ServiceException extends RuntimeException {
    private final String resultCode;
    private final String msg;

    public ServiceException(String resultCode, String msg) {
        super(resultCode + " : " + msg);
        this.resultCode = resultCode;
        this.msg = msg;
    }

    public RsData<Void> getRsData() {
        return new RsData<>(resultCode, msg, null);
    }
}
```

컨트롤러:

```java
Member actor = memberService.findByUsername(username).orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 회원입니다."));
if (!actor.getPassword().equals(password)) throw new ServiceException("401-2", "비밀번호가 일치하지 않습니다.");
```

```bash
./gradlew test && git add . && git commit -m "011"
```

**011-2** — `GlobalExceptionHandler`

```java
@ExceptionHandler(ServiceException.class)
public ResponseEntity<RsData<Void>> handle(ServiceException ex) {
    return new ResponseEntity<>(
            ex.getRsData(),
            BAD_REQUEST
    );
}
```

```bash
./gradlew test && git add . && git commit -m "011-2"
```

**011-3** — HTTP 상태코드를 resultCode(예: `401-1` → 401)에 맞춤

```java
@RestControllerAdvice            // @ControllerAdvice → @RestControllerAdvice (반환값을 JSON 본문으로)
@RequiredArgsConstructor
public class GlobalExceptionHandler {
    ...
    @ExceptionHandler(ServiceException.class)
    public RsData<Void> handle(ServiceException ex, HttpServletResponse response) {
        RsData<Void> rsData = ex.getRsData();

        response.setStatus(rsData.statusCode());

        return rsData;
    }
}
```

```bash
./gradlew test && git add . && git commit -m "011-3"
```

**12강**: `ServiceException`을 만든 이유 = `resultCode`까지 담을 수 있어서.
**13강 총정리**: 서버는 금붕어(기억력 없음) → 모든 요청에 신분증(인증정보)이 필요. 그런데 매번 username/password를
네트워크로 보내고, 앱이 그것을 저장하는 건 보안상 나쁘다 → **API KEY**로 대체.

---

## 014 — 14강, 회원에게 apiKey 추가

`Member.java`

```java
@Column(unique = true)
private String username;
private String password;
private String nickname;
@Column(unique = true)
private String apiKey;

public Member(String username, String password, String nickname) {
    this.username = username;
    this.password = password;
    this.nickname = nickname;
    this.apiKey = UUID.randomUUID().toString();   // 가입 시 랜덤 키 발급
}
```

> 기존 `db_dev.mv.db`가 있으면 기존 회원의 api_key가 null이므로 `db_dev.*` 파일을 지우고 다시 실행하세요.

```bash
./gradlew test && git add . && git commit -m "014"
```

---

## 015 — 15강, 글 작성 인증을 apiKey로 ★

`MemberRepository` / `MemberService`

```java
Optional<Member> findByApiKey(String apiKey);              // Repository

public Optional<Member> findByApiKey(String apiKey) {      // Service
    return memberRepository.findByApiKey(apiKey);
}
```

`ApiV1PostController.write`

```java
public RsData<PostDto> write(
        @RequestBody @Valid PostWriteReqBody reqBody,
        @NotBlank @Size(min = 30, max = 50) String apiKey     // UUID는 36자
) {
    Member actor = memberService.findByApiKey(apiKey).orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 apiKey 입니다."));

    Post post = postService.write(actor, reqBody.title, reqBody.content);
    ...
```

`ApiV1PostControllerTest.t1`

```java
@Autowired
private MemberService memberService;
...
Member actor = memberService.findByUsername("user1").get();
String actorApiKey = actor.getApiKey();

ResultActions resultActions = mvc
        .perform(
                post("/api/v1/posts?apiKey=" + actorApiKey)
        ...
```

```bash
./gradlew test && git add . && git commit -m "015"
```

### 직접 확인하기

```bash
./gradlew bootRun
```

1. 브라우저에서 http://localhost:8080/h2-console 접속 (JDBC URL `jdbc:h2:./db_dev`, user `sa`)
   → `SELECT username, api_key FROM member;` 로 user1의 apiKey 복사
2. Postman 컬렉션 변수 `apiKey`에 붙여넣고 글 작성 요청, 또는:

```bash
# 성공 → 201, "N번 글이 작성되었습니다.", authorName = 유저1
curl -X POST "http://localhost:8080/api/v1/posts?apiKey=<user1의 apiKey>" \
     -H "Content-Type: application/json" -d '{"title":"apikey test","content":"hello"}'

# apiKey 없음 → 400 "apiKey-NotBlank-공백일 수 없습니다"
curl -X POST "http://localhost:8080/api/v1/posts" \
     -H "Content-Type: application/json" -d '{"title":"apikey test","content":"hello"}'

# 틀린 apiKey → 401 "존재하지 않는 apiKey 입니다."
curl -X POST "http://localhost:8080/api/v1/posts?apiKey=00000000-0000-0000-0000-000000000000" \
     -H "Content-Type: application/json" -d '{"title":"apikey test","content":"hello"}'
```

---

## 16강 / 17강 — 정리

- **16강**: apiKey라고 해서 탈취가 더 어려워지는 건 아니다. 다만 유출돼도 비밀번호가 아니므로 피해 규모가 작다.
- **17강**: apiKey는 사람이 외워서 쓰기 어렵다
  → 다음 단계(18강~): 회원가입 → username/password로 **로그인하면 apiKey를 돌려주는** 구조로 개선.

### 해결된 문제 체크리스트

- ~~사칭이 가능하다~~ (010)
- ~~오류 메시지가 통일되지 않는다~~ (011)
- ~~매 요청마다 username/password를 포함~~ (015, apiKey로 대체)
- ~~클라이언트에 username/password 저장~~ (015, apiKey로 대체)
- apiKey는 외우기 어렵다 → 18강 이후
