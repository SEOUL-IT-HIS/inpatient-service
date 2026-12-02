# Inpatient Service (입원·병동)

병원정보시스템(HIS) 마이크로서비스 프로젝트(10명, 10개 서비스, 2026.07~10) 중 **입원·병동 서비스**입니다.
입원요청을 받는 순간부터 병상배정, 입원 확정, 간호기록, 처방, 퇴원까지 병동 업무 흐름을 하나의 서비스로 설계하고, 응급·외래·수납·검사 서비스와 연동했습니다.

## 화면

| 병상 대시보드 | 입원 상세 |
|---|---|
| ![병상 대시보드](docs/screenshots/bed-dashboard.png) | ![입원 상세](docs/screenshots/admission-detail.png) |

| 간호기록 | 처방 요청 |
|---|---|
| ![간호기록](docs/screenshots/nursing-record.png) | ![처방 요청](docs/screenshots/prescription.png) |

## 주요 기능

| 영역 | 내용 |
|---|---|
| 입원 | 입원요청 수신 → 입원 건 생성 → 입원 확정 → 퇴원신청 → 퇴원 확정 (REST API 6개) |
| 병상 | 병상 배정·예약·퇴상·청소 완료, 병동 현황 (API 17개) |
| 간호기록 | 활력징후, 위험도평가, 신체억제대, 간호정보조사, 섭취배설(I&O) 5종 (API 30개) |
| 처방 | 입원 처방 등록·전송·취소, 검사 결과 요약 (API 5개) |
| 공통코드 | 병동 코드(WARD_CD) 중계 (API 1개) |

컨트롤러 12개, REST API 59개, Kafka 토픽 8개(구독 4 / 발행 4)

## 입원 상태 흐름

`REQUESTED → ADMITTED → DISCHARGE_REQUESTED → DISCHARGED`

1. 응급·외래의 입원요청 이벤트를 받아 입원 건 생성 (같은 요청은 중복 처리하지 않음)
2. 병상 배정 후 응급·외래에 배정/거절 회신
3. 입원 확정, 담당의 지정, 간호기록·처방 연동
4. 퇴원신청 시 입원료 청구 이벤트 발행
5. 수납의 정산 완료 이벤트를 받아 퇴원 확정, 병상은 `MAINTENANCE`(청소 후 `EMPTY`)

## 서비스 간 연동

| 연동 | 방식 | 내용 |
|---|---|---|
| Emergency → Inpatient | Kafka | 응급 입원요청 / 병상배정·거절 회신 |
| Outpatient ↔ Inpatient | Kafka + REST | 입원요청·결과 (Kafka), 처방 등록·전송·취소 (REST) |
| Lab → Inpatient | Kafka | 검사 결과 수신 |
| Inpatient ↔ Billing | Kafka | 입원료 청구 발행 / 정산 완료 수신 |
| Inpatient → Admin | REST | 병동 공통코드, 의사·간호사 목록 조회 |

조회처럼 즉시 응답이 필요한 건 REST, 시간이 지나 발생하는 상태 변화는 Kafka로 나눴습니다.

## 기술 스택

- **Backend**: Java 17, Spring Boot 4.1, Spring Data JPA, MyBatis, MapStruct, Spring Kafka, Spring AOP, RestClient, Spring Session(Redis)
- **Frontend (일부 담당)**: Next.js 16, React 19, TypeScript, Redux Toolkit, redux-saga, Tailwind CSS
- **Infra / Data**: Oracle, Apache Kafka(KRaft), Redis, Docker Compose, Gradle
- **Test**: JUnit, H2 인메모리 DB

## 설계에서 신경 쓴 점

### 병상배정 데이터 정합성
- 검증(활성 배정 여부, 병상 상태, 격리실 요건)과 저장·병상 상태 변경을 **하나의 트랜잭션**으로 묶었습니다.
- 배정 회신 이벤트는 `TransactionSynchronization.afterCommit()`에서 발행해 **DB에 확정된 뒤에만** 나가도록 했습니다.
- 병상은 `EMPTY → OCCUPIED → MAINTENANCE → EMPTY`로 전이하며, 점검중 병상만 청소 완료 처리됩니다.

### 간호기록 변경이력을 AOP로 분리
5종 간호기록의 수정·삭제 전 상태를 남기는 로직을 `HistoryTrackingAspect`로 분리해, 서비스 코드는 업무 로직만 갖게 했습니다.

### 입력값·시각 검증
화면 제한만으로는 API 직접 호출을 막을 수 없어서 서버에서 최종 검증합니다. 병원 시간대(Asia/Seoul) 기준으로 통일했고, 에러코드는 26종으로 정리해 전역 예외 처리로 `{code, message, data}` 형식으로 응답합니다.

### 이벤트 처리
같은 요청이 다시 와도 입원 건을 중복 생성하지 않고(멱등), 형식이 깨진 메시지는 무한 재시도하지 않고 건너뜁니다.

## 문제 해결 기록

| 문제 | 원인 | 해결 |
|---|---|---|
| Kafka 리스너가 에러 없이 동작하지 않음 | Spring Boot 4에서 Kafka 자동설정이 별도 모듈로 분리, `spring-kafka`만으로는 리스너·토픽이 무시됨 | `spring-boot-starter-kafka`로 교체 후 3개 연동 시나리오 확인 |
| 당일 입원 건 청구 실패 | 입원일수를 `ChronoUnit.DAYS.between(LocalDateTime, now)`로 계산해 24시간 미만이면 0일 | 날짜 기준 계산, 최소 1일 보장 |
| 퇴원 확정 중 병상 해제 실패 시 불일치 | 퇴원 확정과 병상 해제가 서로 다른 트랜잭션 | 하나의 `@Transactional`로 묶고, 해제 중 예외 시 롤백까지 테스트로 확인 |
| 변경이력 AOP가 실제로는 동작 안 함 | `@TracksHistory`가 인터페이스 메서드에만 선언돼 클래스 기반 포인트컷에 걸리지 않음 | 구현 메서드로 어노테이션 이동, 수동 저장 제거 |
| 처방 취소만 "외래 서비스 사용 불가" | `HttpURLConnection` 기반 RestClient가 PATCH 미지원 | JDK `HttpClient` 기반으로 교체, 가짜 외래 서버로 재현·검증 |
| 체온이 정수로 저장될 수 있음 | 엔티티·DTO·컬럼이 `int` | `double`, `NUMBER(11,1)`로 변경 |
| 날짜가 하루 밀림 | 컨테이너가 UTC라 `LocalDate.now()`가 새벽에 어제 날짜 | `Asia/Seoul` 기준으로 통일 |

## 테스트

H2 인메모리 DB 기반 자동화 테스트 **56개** (실패 0). 공용 Oracle DB를 건드리지 않고 JPA만 띄워 실행합니다.

- 입원 등록 검증 9개, 병상배정 일시 7개, 병상예약 날짜 6개, 격리 병실 4개
- 외래 호출 오류 처리, AOP 변경이력(8개), 퇴원 트랜잭션 롤백 등

## 알려진 한계 / 개선 예정

- **병상 동시 배정**: 조회 후 INSERT 구조라 같은 병상에 동시 요청 시 중복 배정 가능 → 비관적 락(`@Lock(PESSIMISTIC_WRITE)`)과 DB 유니크 인덱스로 보완 예정
- **취소 응답 지연**: 외래 응답이 늦으면 입원·외래 상태가 어긋날 수 있음 → 멱등 취소 처리 방안 검토
- **퇴원신청 서버 검증**: 검사 결과 미수신 시 서버에서 막지 않고 화면에서만 비활성화

## 데모

팀 시연 서버가 있으며, 로그인이 필요해 계정은 면접 때 공유해 드립니다.
(시연 기간에만 운영되어 접속이 안 될 수 있으므로, 화면은 위 스크린샷으로 확인할 수 있습니다.)

## 로컬 실행

### 요구 사항
- JDK 17
- Oracle DB (JPA `ddl-auto=update`로 테이블 자동 생성)
- Redis (`localhost:6379`)
- Apache Kafka (`localhost:9092`) — 없으면 아래 "Kafka 없이 실행" 참고
- 연동 서비스: Patient(`8087`), Admin(`9191`), Outpatient(`8088`)

### 설정
`src/main/resources/application.properties`의 값을 환경에 맞게 수정하거나 환경변수로 덮어씁니다.

| 항목 | 설정 | 기본값 |
|---|---|---|
| DB 접속 | `spring.datasource.url/username/password` | (환경에 맞게 설정) |
| Redis | `spring.data.redis.host/port`, `REDIS_PASSWORD` | `localhost:6379` |
| Kafka | `spring.kafka.bootstrap-servers` | `localhost:9092` |
| 연동 서비스 | `app.{patient,admin,outpatient}-service.host/port` | `localhost` / 8087 / 9191 / 8088 |

### 실행
```bash
./gradlew bootRun
```
서버는 `8086` 포트에서 시작합니다.

### Kafka 없이 실행
브로커가 없어도 독립적으로 실행·테스트할 수 있습니다. `application-local.properties`를 만들어 아래를 넣고 `local` 프로필로 실행하세요.
```properties
app.kafka.enabled=false
```
```bash
./gradlew bootRun --args='--spring.profiles.active=local'
```
이 경우 퇴원신청 시 청구 이벤트 발행과 정산 완료 구독은 모두 건너뜁니다.

### 테스트
```bash
./gradlew test
```
H2 인메모리 DB를 사용하므로 Oracle이나 Kafka 없이 실행됩니다.

## 담당

- Inpatient Service 백엔드 전체, 입원 관련 프론트 화면 일부
- 로그인·인증·공통코드 원천 데이터는 Admin Service 담당자의 구현을 연동해 사용했습니다.
