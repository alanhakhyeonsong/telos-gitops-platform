# telos-gitops-platform

테넌트 `platform` 의 GitOps 저장소다. Telos 가 자기 앱(Telos 포털)을 사용자 앱과 **같은 배포 경로**로 Management 클러스터에 배포한다. 포털은 nhncloud 프로필에서 `https://portal.telos-srep.cloud` 로 열린다.

> Telos 는 개인 기술 검증을 위한 멀티 클러스터 GitOps 배포 플랫폼이다. 설계 원본은 [`telos-platform`](https://github.com/alanhakhyeonsong/telos-platform) (설계서 §3.11.5, [ADR 0012](https://github.com/alanhakhyeonsong/telos-platform/blob/main/docs/adr/0012-tenant-gitops-repositories-and-pipeline-standard.md)).

## 앱

| 앱 | 소스 | 배포 대상 | 설명 |
|---|---|---|---|
| `portal-api` | `telos-portal` (`portal-app/Jenkinsfile`) | `mgmt-kr1` (로컬 `mgmt`) | 포털 BE (BFF) |
| `portal-web` | `telos-portal` (`frontend/Jenkinsfile`) | `mgmt-kr1` (로컬 `mgmt`) | 포털 FE |
| `portal-provisioner` | `portal-api` 와 같은 이미지 | `mgmt-kr1` | 클러스터 안 프로비저너. 자기 빌드·Jenkins Job 이 없고, `portal-api` 빌드의 게시 단계가 두 앱 `values-image.yaml` 을 같은 digest 로 갱신한다. 사용자 라우트 없음 |
| `cert-manager-webhook-dnsplus` | `telos-platform` | 없음 (빌드 전용) | DNS-01 솔버 이미지 빌드 전용 앱 (ADR 0025). `environments: []`·`autoDeploy: false` 라 Application·네임스페이스가 없다. Mirror 단계가 GHCR 로 복사하고, 배포는 `telos-gitops/clusters/mgmt-kr1/cert-manager-webhook-dnsplus` 가 GHCR digest 로 한다 |

로컬 프로필(`mgmt`)은 2026-11-25 부터 진행하지 않는다.

## 구조

| 경로 | 내용 |
|---|---|
| `apps/<app>/app.yaml` | 앱 메타데이터 (표준 앱 차트 버전, 배포 환경, 소스 저장소, Jenkinsfile 경로) |
| `apps/<app>/values.yaml` | 표준 앱 차트 values |
| `apps/<app>/envs/<CLUSTER_ID>/values.yaml` | 환경별 values |
| `apps/<app>/envs/<CLUSTER_ID>/values-image.yaml` | 이미지 digest. CI 게시 단계만 쓴다 |

## 규칙

- 앱 네임스페이스·인가 정책 ConfigMap·비밀값 스토어·서명 검증은 이 저장소가 아니라 `telos-gitops/clusters/<mgmt>/portal` 에 있다.
- 바꾸는 방법은 PR 이다. Argo CD 는 이 저장소의 `main` 을 읽는다.
- `values-image.yaml` 은 사람이 고치지 않는다.
- Secret 값을 넣지 않는다. ExternalSecret 참조만 둔다.
- 작업 규칙은 [CLAUDE.md](CLAUDE.md).

## 라이선스

[Apache License 2.0](LICENSE). Copyright 2026 HakHyeon Song.
