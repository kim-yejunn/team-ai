# 오라클 운영 환경 측정 기록 (2026-12-03)

Oracle Cloud 운영 환경에서 측정한 k6 수집 부하, Java 25 AOT(Leyden) 캐시 비교, 무중단/저중단 배포 끊김 개선, 공개 직후 실사용 지표를 정리한 문서이다.

---

## 1. 측정 환경

| 항목 | 사양 / 버전 |
|---|---|
| 호스트 | Oracle Cloud ARM64 2 vCPU, 12 GB RAM |
| 런타임 | JDK 25.0.5.1 (Temurin JRE `25.0.5.1_2-jre-noble`, SerialGC, `MaxRAMPercentage=60`) |
| 데이터베이스 | PostgreSQL 17 (`17.12`) |
| 배포 구성 | Docker Compose (`deploy/compose.prod.yaml`) |

---

## 2. k6 수집 API 부하 측정 (2026-11-29)

격리된 Docker Compose 환경에서 [`perf/k6/ingest-smoke.js`](../../perf/k6/ingest-smoke.js)(6 VU, 30초)을 실행한 결과이다.

| 지표 | 측정값 |
|---|---|
| 단건 수집 (`POST /v1/events`) | 810요청, p95 `30.18ms`, HTTP 오류율 `0%` |
| 배치 수집 (`POST /v1/events/batch`) | 161요청, p95 `86.30ms`, HTTP 오류율 `0%` |

- **11/24 로컬 기준선과의 차이:** [`docs/perf/baseline-2026-11-24.md`](./baseline-2026-11-24.md)은 Apple M1 로컬 환경(단건 720건 p95 `61.06ms`, 배치 144건 p95 `197.44ms`)에서 잰 값이고, 이번 측정은 오라클 서버의 격리 Compose 환경에서 재실행한 값이다.

---

## 3. Java 25 AOT(Leyden) 캐시 비교 및 적용 (2026-12-03)

동일 호스트(2 vCPU)의 격리된 PostgreSQL 17 환경에서 4가지 기동 방식을 비교했다. 앱 컨테이너는 2 CPU, 1536 MiB 메모리 한도로 실행했다.

| 방식 | 기동 (health UP / Spring Started) | 첫 요청 (p50 / p95) | 처리량 (초당 요청) | 이미지 크기 |
|---|---:|---:|---:|---:|
| 0. fat JAR | 12.06초 / 10.92초 | 341.63ms / 352.85ms | 431.81/초 | 581 MB |
| 1. 풀기만 (unpack) | 11.41초 / 10.44초 | 152.48ms / 177.24ms | 436.06/초 | 581 MB |
| 2. AOT (`onRefresh` 훈련) | 6.91초 / 5.79초 | 141.05ms / 150.30ms | 439.94/초 | 750 MB |
| 3. AOT (요청 훈련) | 7.00초 / 5.96초 | 37.86ms / 47.27ms | 435.73/초 | 773 MB |

- **처리량 해석:** 4가지 방식의 초당 요청 수 차이(+0.91%~+1.88%)는 측정 편차 범위 안이다.
- **운영 적용 결과:** 배포 시 임시 DB로 `onRefresh` 훈련을 수행하는 방식(2번)을 운영에 적용했다([`docs/adr/0020-aot-cache-at-deploy.md`](../adr/0020-aot-cache-at-deploy.md), [`deploy/train-aot.sh`](../../deploy/train-aot.sh)). 적용 후 운영 서버의 Spring 기동 시간은 `11.29초 → 6.33초`로 줄었다.
- **폴백 동작:** [`deploy/start-server.sh`](../../deploy/start-server.sh)는 `/app/teamai.aot` 파일이 없을 경우 AOT 캐시 없이 일반 `java -jar /app/app.jar`로 기동한다.

---

## 4. 배포 끊김 시간 단축 (2026-12-03)

외부 0.2초 간격 헬스체크 기준으로 측정한 배포 중 서비스 끊김 시간이다.

| 구분 | 끊김 시간 |
|---|---:|
| 개선 전 | `14.9초` |
| 개선 후 | `7.5초` |

- **원인:** 서버 빌드 환경에서 Docker Buildx 기본 빌드 증명(attestation)이 이미지에 붙으면서, 변경이 없는 PostgreSQL 컨테이너까지 배포마다 재생성되고 있었다.
- **조치:** [`deploy/deploy.sh`](../../deploy/deploy.sh)의 빌드 명령에 `BUILDX_NO_DEFAULT_ATTESTATIONS=1`을 지정해 기본 attestation 생성을 껐다(커밋 `1f62ac4`, `545d555`).

---

## 5. 공개 직후 실사용 지표 (2026-12-03)

공개 직후 커뮤니티 안내 이후 운영 서버에서 집계한 외부 유입 수치이다(시연 팀 제외).

- **유입 규모:** 외부 2개 팀, 팀원 7명
- **요청 및 오류:** 5분간 API 요청 약 54건, 서버 오류 0건
- **집계 방법:** 운영 PostgreSQL 데이터베이스의 팀·팀원 테이블과 서버 애플리케이션 로그를 기준으로 집계했다.
