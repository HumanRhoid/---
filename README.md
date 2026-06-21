# 🚀 Spring Boot Backend Core Architecture & Concept Study

> 본 문서는 프로젝트 개발 및 스프링 아키텍처 학습 과정에서 깊이 있게 파고든 핵심 원리와 개념들을 정립하기 위한 기록입니다.
> 단순 문법 암기를 넘어 **"왜(Why) 이 기술을 사용하는가"** 에 초점을 맞추어 정리했습니다.

---

## 목차

1. [웹 보안 및 데이터 흐름 (CORS & DTO)](#1-웹-보안-및-데이터-흐름-cors--dto)
2. [현대적 에러 핸들링 아키텍처](#2-현대적-에러-핸들링-아키텍처)
3. [Spring vs Pure Java (이해의 흐름 전환)](#3-spring-vs-pure-java-이해의-흐름-전환)
4. [영속성 레이어 패턴 (JPA & DB)](#4-영속성-레이어-패턴-jpa--db)

---

## 1. 웹 보안 및 데이터 흐름 (CORS & DTO)

### 💡 CORS (Cross-Origin Resource Sharing) 정책

- **정의:** 웹 브라우저가 구현하고 있는 보안 규칙으로, 서로 다른 출처(Origin) 간에 안전하게 리소스를 공유할 수 있도록 브라우저와 서버가 합의하는 메커니즘입니다.
- **핵심 동작 메커니즘:**
  - 브라우저는 요청 시 헤더에 자신의 출처(`Origin`)를 실어 보냅니다.
  - 서버는 응답 헤더에 허용할 출처 목록(`Access-Control-Allow-Origin`)을 내려줍니다.
  - **주체:** 차단과 허용의 최종 판단은 서버가 아닌 **웹 브라우저**가 수행합니다. (서버 간 통신이나 Postman에서는 CORS 에러가 발생하지 않는 이유)

### 🔄 HTTP Request Body → DTO 변환 원리

- **역직렬화(Deserialization):** 네트워크를 통해 들어온 JSON 텍스트 문자열을 자바 객체로 변환하는 과정입니다.
- **Spring 내부 동작:** 스프링 부트에 내장된 **Jackson 라이브러리**가 이 역직렬화를 자동으로 수행합니다.
- **Java 14+ Record의 활용:**

```java
public record MemberRequest(String name, String email, String password) {}
```

`record` 문법을 사용하면 컴파일러가 생성자, Getter, `toString()` 등을 자동으로 생성하므로 Lombok 어노테이션이 요구되지 않습니다. 단, JSON 바디를 이 객체에 매핑하기 위해 컨트롤러 파라미터에는 스프링의 **`@RequestBody`** 가 반드시 필요하며, 유효성 검증 시에는 필드 내부에 `@NotBlank` 등의 검증용 어노테이션이 요구됩니다.

---

## 2. 현대적 에러 핸들링 아키텍처

### 🛠️ 왜 `@RestControllerAdvice`를 직접 구현해야 하는가?

- **JSP 시절과의 차이:** 과거 SSR(Server Side Rendering) 방식에서는 톰캣이나 내장 WAS가 에러 화면(HTML)을 직접 그려서 브라우저에 던져주면 끝났습니다.
- **현대 REST API 환경:** 백엔드는 화면을 모른 채 순수 데이터(JSON)만 프론트엔드(React, Next.js 등)나 모바일 앱에 제공해야 합니다.
- **일관된 JSON 응답의 필요성:** 내장 톰캣/스프링이 주는 기본 에러 JSON은 필드별 유효성 검증 실패 등 상세한 에러 상황을 구체적으로 담지 못합니다. 프론트엔드가 에러 코드를 일관되게 파싱하여 UI(토스트 메시지, 입력 폼 하단 빨간 글씨 등)를 동적으로 그려낼 수 있도록 **개발자가 에러 데이터 규격을 직접 가공 및 통일(Customizing)** 해야 합니다.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    record ErrorResponse(int status, String message, Object errors) {}

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ErrorResponse> handleValidation(MethodArgumentNotValidException e) {
        // 필드별 검증 실패 정보를 가공해서 프론트엔드에 일관된 형식으로 전달
        var errors = e.getBindingResult().getFieldErrors().stream()
            .map(fe -> fe.getField() + ": " + fe.getDefaultMessage())
            .toList();
        return ResponseEntity.badRequest()
            .body(new ErrorResponse(400, "Validation failed", errors));
    }
}
```

---

## 3. Spring vs Pure Java (이해의 흐름 전환)

| 구분 | 생 자바 (Pure Java) | 스프링 (Spring) |
|------|-------------------|----------------|
| **흐름** | 파일 중심 — 위에서 아래로 순차 실행 | 빈(Bean) 중심 — 런타임에 객체가 동적으로 조립 |
| **이해 방법** | 파일만 읽으면 100% 이해 가능 | 메모리상 객체가 어떻게 살아있는지 동적 관점 필요 |
| **제어권** | 개발자가 직접 `new` 로 객체 생성 | IoC 컨테이너(스프링)가 객체 생성 및 주입 |
| **핵심 개념** | 순차적 절차 프로그래밍 | IoC, DI, AOP, 다형성 |

- **제어의 역전(IoC)과 다형성이 지배하는 영역:** 개발자는 파일로 설계도만 던질 뿐, 런타임에 스프링이 파일 뒤에서 동적 프록시(Proxy)를 생성하거나 인터페이스에 구현체를 동적으로 꽂아 넣습니다.
- **`@Transactional` 동작 원리:** 개발자가 작성한 `PostService` 클래스는 런타임에 스프링이 이를 감싸는 **프록시 객체**를 생성합니다. 실제 메서드 호출 전후로 트랜잭션 시작/커밋/롤백 로직이 자동으로 끼어드는 이유가 바로 이 프록시 패턴 때문입니다.

---

## 4. 영속성 레이어 패턴 (JPA & DB)

### 🗑️ 소프트 딜리트 (Soft Delete) 패턴

- **개념:** SQL의 `DELETE` 명령으로 데이터베이스 행(레코드)을 물리적으로 파괴(Hard Delete)하지 않고, `deletedAt` 같은 타임스탬프 필드에 삭제 시각을 기록하여 서비스상에서만 안 보이게 숨기는 패턴입니다.
- **구현 위치:** 두 곳에 상호 유기적으로 구현됩니다.

```java
// 1. 엔티티: 삭제 상태를 기억하는 필드
@Entity
public class Post {
    private LocalDateTime deletedAt; // null이면 활성, 값이 있으면 삭제됨

    public void delete() {
        this.deletedAt = LocalDateTime.now();
    }

    public boolean isDeleted() {
        return deletedAt != null;
    }
}

// 2. 리포지토리: 삭제된 데이터를 필터링하여 조회
public interface PostRepository extends JpaRepository<Post, Long> {
    @Query("SELECT p FROM Post p WHERE p.deletedAt IS NULL")
    List<Post> findAllActive();
}
```

### 🔍 읽기 전용 트랜잭션 (`@Transactional(readOnly = true)`)

조회 메서드나 클래스 레벨에 읽기 전용 트랜잭션을 명시해야 하는 명확한 아키텍처적 이유:

| 이유 | 설명 |
|------|------|
| **데이터 일관성** | 하나의 로직 안에서 여러 번 조회해도 최초 조회 시점의 스냅샷 유지 |
| **JPA 플러시 최적화** | 변경 감지를 위한 메모리 스냅샷 보관 안 함 → 플러시 생략 → 성능 향상 |
| **DB 부하 분산 (CQRS)** | 쓰기 DB(Master)와 읽기 DB(Slave) 분리 시 스프링이 자동 라우팅 |

```java
@Service
@Transactional(readOnly = true) // 클래스 레벨: 기본 읽기 전용
public class MemberService {

    public List<MemberResponse> findMembers() { ... } // 읽기 전용 트랜잭션 적용

    @Transactional // 메서드 레벨 재정의: 쓰기 가능 트랜잭션
    public MemberResponse join(MemberRequest request) { ... }
}
```

---

## 5. 패키지 아키텍처 (Domain-based Structure)

### 📁 egobook 참조 아키텍처

단순 기능별(`controller/`, `service/`, `repository/`) 분류 대신 **도메인 중심** 구조를 채택합니다.

```
com.example
├── global/                    # 전역 횡단 관심사
│   ├── config/                # Security, CORS 설정
│   ├── filter/                # HTTP 로깅 필터
│   └── exception/             # 전역 예외 핸들러
└── domain/                    # 비즈니스 도메인
    ├── member/
    │   ├── controller/
    │   ├── service/
    │   ├── repository/
    │   ├── entity/
    │   ├── dto/               # Request / Response Record
    │   └── mapper/            # Entity ↔ DTO 변환
    ├── post/
    │   └── ...
    └── comment/
        └── ...
```

### 🗺️ Mapper 패턴 도입 이유

`static from()` 메서드를 DTO 내부에 두는 방식 대신 별도 `@Component`로 분리:

```java
// ❌ 이전 방식: DTO가 Entity를 알아야 함 (역방향 의존성)
public record MemberResponse(...) {
    public static MemberResponse from(Member member) { ... }
}

// ✅ 현재 방식: Mapper가 변환 책임 전담
@Component
public class MemberMapper {
    public Member toEntity(MemberRequest req) { ... }
    public MemberResponse toResponse(Member member) { ... }
}
```

**이점:** DTO는 순수 데이터 계약(Record)으로만 존재하고, 변환 로직은 Mapper에 집중됩니다. 내부 엔티티 구조 변경 시 DTO를 수정할 필요가 없습니다.

---

## 6. MSA 확장 관점

### 🏗️ 바운디드 컨텍스트 (Bounded Context)

각 도메인(Member, Post, Comment)은 독립적으로 배포·확장 가능한 서비스로 분리될 수 있어야 합니다.

| 모놀리식 (현재) | MSA (미래) |
|---------------|-----------|
| 단일 DB, 물리적 FK 존재 | 도메인별 독립 DB |
| DB 레벨 참조 무결성 보장 | **애플리케이션 레벨 검증**으로 대체 |
| `@ManyToOne` JPA 조인 | 이벤트 기반 통신 (Kafka 등) |

```java
// MSA에서는 DB FK가 없으므로, 서비스 레이어에서 직접 검증
public CommentResponse create(Long postId, Long memberId, CommentRequest req) {
    // FK 없이 애플리케이션 레벨에서 존재 확인
    Post post = postRepository.findActiveById(postId)
        .orElseThrow(() -> new IllegalArgumentException("Post not found"));
    Member member = memberRepository.findById(memberId)
        .orElseThrow(() -> new IllegalArgumentException("Member not found"));
    ...
}
```

---

*마지막 업데이트: 2026-06-21*
