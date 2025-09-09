# 도메인 구조 개요

```
umc.product
├── domain
│   ├── member
│   └── notice
└── global
```

- **domain/**: 도메인 단위 관심사 분리(각 도메인 독립 비즈니스 계층)
- **global/**: 전역 공통(예외 처리, 공통 응답, 설정 등)


# notice 도메인 구성 예시

```
notice
├── adviser
├── controller
├── converter
│   └── response
├── dto
│   ├── request
│   └── response
│       ├── api/              // 최종 API 응답 DTO (클라이언트 JSON 스키마)
│       └── readmodel/        // 서비스 조회 반환(ReadModel)
├── entity
│   ├── enum
│   └── Notice.java
├── mapper
├── repository
├── service
│   ├── NoticeCommandService.java // Port(인터페이스)
│   ├── NoticeQueryService.java   // Port(인터페이스)
│   └── impl
│       └── NoticeServiceImpl.java // Adapter(구현체)
└── status

```


# 폴더/역할 정의

### controller

- HTTP 요청 수신 → **adviser만 호출**
- 비즈니스 로직 없음
- 응답은 항상 `BaseResponse<T>` 형태

### adviser

- **비즈니스 흐름 조율 계층**(여러 도메인 Port 조합 가능)
- 서비스(Port) 반환값을 **converter**로 최종 응답 DTO로 변환
- 에러/상태 매핑(`status`) 처리

### service (Port + Adapter)

- **Port(인터페이스)**: 외부에 공개되는 도메인 계약
    - 예) `NoticeCommandPort`, `NoticeQueryPort`
- **Adapter(구현체)**: Port 구현, JPA/외부 API 의존은 내부에 캡슐화
- **반환 규칙(중요)**
    - **쓰기(Command)**: `CommandResult<ID>` (공통)
    - **읽기(Query)**: `ReadModel` (도메인별)
    - **엔티티 반환 금지**
- 타 도메인 직접 의존 금지(SRP 유지)

### converter

- `ReadModel`/`CommandResult` → **dto/response/api** 로 변환(출력 전용)

### dto

- **request**: 외부 입력 + validation
- **response**
    - **readmodel/**: **서비스 조회 반환** 전용(RM)
    - **api/**: **실제 API 응답 DTO**(클라이언트 JSON 스키마)
    - 필요 시 readmodel과 api DTO가 동일할 수 있으나, 기본은 **분리** 권장

### entity

- JPA 매핑 객체(내부 전용: 외부 노출 금지)

### mapper

- `dto/request → Command/Query` 또는 `dto/request → Entity` (입력 방향)
- 저장/수정 시 필요한 엔티티 조립 책임

### repository

- 영속성 계층(JpaRepository/QueryDSL)
- **조회 성능**: 가능하면 **프로젝션/쿼리 DTO**로 바로 `ReadModel`에 매핑

### status

- 도메인 에러코드/상태 정의(예: `NoticeErrorStatus`)


# global(전역) 구성

```
global
└── response
    ├── BaseResponse.java     // 컨트롤러 최종 래퍼
    ├── CommandResult.java    // 쓰기 표준 반환(공통)
    └── ServiceResult.java    // (옵션) 성공/실패 표현체

```

- `GlobalExceptionHandler`, `SwaggerConfig`, 공통 Enum 등

---

# 서비스 반환 규칙(핵심)

## Command(쓰기)

- **반환:** `CommandResult<ID>`
- 필드 예시: `id`, `at(발생시각)`, `success`, `message`, `version(옵션)`
- 예외 남발 대신 `ServiceResult`/에러코드로 표현 가능(시스템 예외는 throw)

```java
// global/response/CommandResult.java
public record CommandResult<ID>(ID id, Long version, Instant at, boolean success, String message) {}

```

```java
// service Port
public interface NoticeCommandPort {
    CommandResult<Long> create(CreateNoticeCommand cmd);
    CommandResult<Long> update(UpdateNoticeCommand cmd);
    CommandResult<Long> delete(DeleteNoticeCommand cmd);
}

```

## Query(조회)

- **반환:** 도메인별 **ReadModel** (또는 `Page<ReadModel>`)
- 엔티티 노출 금지. 프로젝션 기반 매핑 권장

```java
// notice/dto/response/readmodel/NoticeDetailRM.java
public record NoticeDetailRM(Long id, String title, String content,
                             NoticeType type, Instant createdAt, Instant updatedAt) {}

public interface NoticeQueryPort {
    NoticeDetailRM getById(Long id);
    Page<NoticeSummaryRM> search(NoticeSearchQuery q, Pageable pageable);
}

```


# “진짜 API 응답값” 정의 위치

- **클라이언트 최종 JSON 스키마**는 각 도메인의
    
    `dto/response/api/` 에 **Response DTO**로 정의
    

예)

```
notice/dto/response/api/
├── CreateNoticeResponse.java
└── NoticeDetailResponse.java

```

컨트롤러는 항상 `BaseResponse<응답DTO>` 로 반환:

```java
@PostMapping("/notices")
public BaseResponse<CreateNoticeResponse> create(@Valid @RequestBody CreateNoticeRequest req) {
    return noticeAdviser.create(req);
}

```


# 데이터 흐름(요청→응답)

## 생성(쓰기)

1. **controller**: 요청 수신 → adviser 호출
2. **adviser**: `request → CreateNoticeCommand`(mapper) 변환 → `NoticeCommandPort.create()`
3. **service(Adapter)**: 도메인 로직, 저장 → **`CommandResult<Long>` 반환**
4. **adviser**: `CommandResult → CreateNoticeResponse`(converter)
5. **controller**: `BaseResponse<CreateNoticeResponse>` 로 반환

## 상세 조회(읽기)

1. **controller** → adviser
2. **adviser**: `NoticeQueryPort.getById(id)` 호출
3. **service(Adapter)**: 조회 → **`NoticeDetailRM` 반환**
4. **adviser**: `NoticeDetailRM → NoticeDetailResponse`(converter)
5. **controller**: `BaseResponse<NoticeDetailResponse>` 반환


# 다른 서비스와의 협력(RM의 쓰임새)

- **ReadModel(RM)** 은 **조회 전용 스냅샷**으로,
    
    **다른 도메인/다른 서비스가 우리 값을 필요로 할 때의 계약 객체**로 사용
    
- MSA로 분리되면 **RM = 서비스 간 API 응답 스키마**가 됨(버전 필드 포함 권장)


# 예시 코드 뼈대

```java
// notice/service/NoticeQueryPort.java
public interface NoticeQueryPort {
    NoticeDetailRM getById(Long id);
    Page<NoticeSummaryRM> search(NoticeSearchQuery q, Pageable pageable);
}

// notice/service/NoticeCommandPort.java
public interface NoticeCommandPort {
    CommandResult<Long> create(CreateNoticeCommand cmd);
}

// notice/service/impl/NoticeServiceImpl.java (Adapter)
@Service
@RequiredArgsConstructor
class NoticeServiceImpl implements NoticeQueryPort, NoticeCommandPort {
    private final NoticeRepository noticeRepository;

    @Override
    public CommandResult<Long> create(CreateNoticeCommand cmd) {
        var notice = new Notice(cmd.title(), cmd.content(), cmd.type(), cmd.authorId());
        var saved = noticeRepository.save(notice);
        return new CommandResult<>(saved.getId(), saved.getVersion(), Instant.now(), true, null);
    }

    @Override
    public NoticeDetailRM getById(Long id) {
        var n = noticeRepository.findById(id).orElseThrow(() -> new NotFoundException("notice"));
        return new NoticeDetailRM(n.getId(), n.getTitle(), n.getContent(), n.getType(),
                                  n.getCreatedAt(), n.getUpdatedAt());
    }
}

```

```java
// notice/adviser/NoticeAdviser.java
public BaseResponse<CreateNoticeResponse> create(CreateNoticeRequest req) {
    var cmd = noticeMapper.toCreateCommand(req, currentUserId());
    var result = noticeCommandPort.create(cmd);
    var resp = noticeResponseConverter.toCreateResponse(result);
    return BaseResponse.ok(resp);
}

```

```java
// notice/converter/response/NoticeResponseConverter.java
@Component
public class NoticeResponseConverter {
    public CreateNoticeResponse toCreateResponse(CommandResult<Long> r) {
        return new CreateNoticeResponse(r.id(), r.at());
    }
    public NoticeDetailResponse toDetailResponse(NoticeDetailRM rm) {
        return new NoticeDetailResponse(rm.id(), rm.title(), rm.content(),
                                        rm.type().name(), rm.createdAt(), rm.updatedAt());
    }
}

```


# 팀 컨벤션(최종)

1. **controller → adviser만 참조**, 비즈니스 로직 금지
2. **adviser** 에서만 다도메인 조합/조율, 반환 DTO 변환 책임
3. **service는 Port(인터페이스) + Adapter(구현체)** 구조
4. **서비스 반환:**
    - Command → **`CommandResult<ID>`(global/response)**
    - Query → **`ReadModel`(domain/dto/response/readmodel)**
    - **엔티티 반환 금지**
5. **입력 변환:** `dto/request → Command/Query`(mapper)
6. **출력 변환:** `ReadModel/CommandResult → dto/response/api`(converter)
7. **리포지토리 조회는 프로젝션/쿼리DTO 우선**, N+1 방지
8. **에러 매핑 표준화:** `status` ↔ `BaseResponse`/`ServiceResult`