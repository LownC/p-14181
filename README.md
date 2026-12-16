# p-14181

Spring Boot 인증/인가 강의([slog.gg/p/14181](https://www.slog.gg/p/14181))를 따라 만든 학습용 프로젝트입니다.
글·댓글 REST API에 **apiKey 기반 인증**과 **작성자 권한체크**를 단계별로 붙여 갑니다.

> 강의 순서대로 `001`, `002`, ... 형태의 커밋 제목으로 진행했습니다. 커밋 로그가 곧 학습 기록입니다.

## 기술 스택

- Java 25, Spring Boot 4.2.0, Gradle (Kotlin DSL)
- Spring Web MVC, Spring Data JPA, Bean Validation
- H2 (개발용 인메모리 DB), Lombok
- SpringDoc OpenAPI (Swagger UI)
- 테스트: JUnit 5, MockMvc

## 실행

```bash
./gradlew bootRun     # 서버 실행
./gradlew test        # 테스트 실행
```

- Swagger UI: `http://localhost:8080/swagger-ui/index.html`
- H2 콘솔: `http://localhost:8080/h2-console`

앱 시작 시 샘플 데이터가 들어갑니다. 회원은 `admin`, `user1`, `user2`, `user3`이고 비밀번호는 모두 `1234`입니다.

## API

| 구분 | 메서드 | 경로 | 인증 |
|---|---|---|---|
| 회원 | POST | `/api/v1/members` | - |
| 회원 | POST | `/api/v1/members/login` | - |
| 회원 | DELETE | `/api/v1/members/logout` | - |
| 회원 | GET | `/api/v1/members/me` | 필요 |
| 관리자 | GET | `/api/v1/adm/members`, `/api/v1/adm/members/{id}` | 관리자 |
| 관리자 | GET | `/api/v1/adm/posts/count` | 관리자 |
| 글 | GET | `/api/v1/posts`, `/api/v1/posts/{id}` | - |
| 글 | POST | `/api/v1/posts` | 필요 |
| 글 | PUT / DELETE | `/api/v1/posts/{id}` | 필요 (작성자만) |
| 댓글 | GET | `/api/v1/posts/{postId}/comments`, `.../{id}` | - |
| 댓글 | POST | `/api/v1/posts/{postId}/comments` | 필요 |
| 댓글 | PUT / DELETE | `/api/v1/posts/{postId}/comments/{id}` | 필요 (작성자만) |

모든 응답은 `RsData` 형식이며, `resultCode`의 앞 세 자리가 HTTP 상태 코드입니다.

```json
{ "resultCode": "200-1", "msg": "1번 글이 수정되었습니다." }
```

## 인증/인가

**인증(401)** 은 "누구인지" 확인하는 단계이고, **인가(403)** 는 "그 일을 할 권한이 있는지" 확인하는 단계입니다.

apiKey는 두 가지 방법으로 보낼 수 있습니다. 둘 다 있으면 헤더가 우선입니다.

1. `Authorization: Bearer {apiKey}` 또는 `Bearer {apiKey} {accessToken}` 헤더 (앱 환경)
2. `apiKey`, `accessToken` 쿠키 (웹 환경). 로그인 시 `path=/`, `HttpOnly`로 발급되어 JS에서 읽을 수 없고 요청마다 자동 전송됩니다. 로그아웃하면 `Max-Age=0`으로 삭제됩니다.

로그인하면 apiKey(refresh token 역할)와 함께 JWT **accessToken**(유효 20분)이 발급됩니다. 인증할 때 accessToken이 유효하면 그것으로 회원을 찾고, 없거나 만료되었으면 apiKey로 조회합니다.

| 코드 | 의미 |
|---|---|
| 401-1 | 인증 정보 없음 (로그인 후 이용해주세요.) |
| 401-2 | Authorization 헤더가 Bearer 형식이 아님 |
| 401-3 | 유효하지 않은 apiKey |
| 403-1 | 권한 없음 (관리자 전용 API 접근 등) |
| 403-2 | 삭제 권한 없음 |

## 구조

```
com.back
├─ domain
│  ├─ member/member   회원 (entity, service, controller, dto)
│  └─ post
│     ├─ post         글
│     └─ postComment  댓글
└─ global
   ├─ app             AppConfig (환경 판별, PasswordEncoder 빈)
   ├─ security        SecurityConfig, CustomAuthenticationFilter
   ├─ rq              요청 컨텍스트 (인증, 쿠키/헤더 읽기, 쿠키 쓰기)
   ├─ rsData          공통 응답 형식
   ├─ exception       ServiceException
   ├─ globalExceptionHandler  예외 → 응답 변환
   └─ initData        샘플 데이터
```

- `Rq`: 요청 컨텍스트입니다. `getActor()`는 시큐리티 `SecurityContext`에 등록된 회원(`SecurityUser`)을 반환하고, 쿠키·헤더 읽기/쓰기도 담당합니다. 인증은 `CustomAuthenticationFilter`가 처리합니다.
- 권한체크는 도메인 규칙이므로 엔티티(`Post`, `PostComment`)의 `checkActorCanModify/Delete`가 담당합니다.

## 진행 상황

강의 1~132강까지 완료했습니다.

| 강 | 내용 |
|---|---|
| 1~24 | 회원가입, 로그인, apiKey 인증, 예외 처리, 테스트 |
| 25~30 | 글·댓글 인증/권한체크 |
| 31~36 | `Rq` 도입, 권한체크를 엔티티로 이동 |
| 37~40 | 인증·권한 테스트 보강, 내 정보 API |
| 41~47 | 로컬 스토리지 vs 쿠키, XSS, HttpOnly (개념) |
| 48~52 | 로그인 쿠키 발급, 쿠키로 인증, `getActor` 리팩토링 |
| 53~59 | 샘플 회원 apiKey 편의 설정(`AppConfig`로 운영 제외), 로그아웃, Swagger Bearer 인증, 쿠키 삭제 통합 |
| 60~75 | JWT 액세스 토큰: jjwt, `Ut.jwt`, `AuthTokenService`, 설정 파일 분리, 로그인 시 발급, `getActor`에서 우선 사용 |
| 76~89 | JWT 개념 정리, accessToken payload(`id`, `username`, `name`)로 DB 조회 없이 인증, 만료 시 apiKey로 재발급(쿠키·`Authorization` 응답 헤더) |
| 90~94 | 관리자 API(`/api/v1/adm/...`): 회원 다건·단건 조회, 글 개수 조회, 관리자만 접근(403-1), `me` 응답 단순화 |
| 95~112 | Spring Security 도입: `SecurityConfig`, BCrypt 비밀번호 암호화, `CustomAuthenticationFilter`에서 apiKey/accessToken 추출·인증·재발급, 필터 예외를 JSON으로 응답 |
| 113~122 | 시큐리티 인증 객체: `SecurityContextHolder`에 `SecurityUser`(id, name) 등록, 관리자에게 `ROLE_ADMIN`, 경로별 접근 규칙(`/api/*/adm/**`는 ADMIN), 401/403 JSON 응답 핸들러, 컨트롤러의 수동 권한 체크 제거, `Rq`는 필터가 넣어 준 actor를 사용 |
| 123~132 | `SecurityContext`에서 actor 조회, Bearer 형식 오류(401-2) 테스트, 인증 실패 응답을 `RsData`로 직렬화(`Ut.json`), Swagger 요약, formLogin·httpBasic 비활성화, `` 테스트, `CustomUserDetailsService`, 쿠키 보안 속성, CORS를 `SecurityConfig`로 이동(`WebMvcConfig` 삭제) |
