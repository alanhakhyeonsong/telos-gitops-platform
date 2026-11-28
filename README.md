# telos-gitops-platform

테넌트 `platform` 의 GitOps 저장소다 (telos-platform design.md §3.11.5, 5-5 D4). 플랫폼이 자기 앱(Telos 포털)을 사용자 앱과 같은 경로로 배포한다.

| 경로 | 내용 |
|---|---|
| `apps/<app>/app.yaml` | 앱 메타데이터 (표준 앱 차트 버전, 배포 대상 환경, 소스 저장소, Jenkinsfile 경로) |
| `apps/<app>/values.yaml` | 표준 앱 차트 values |
| `apps/<app>/envs/<CLUSTER_ID>/values.yaml` | 환경별 values |
| `apps/<app>/envs/<CLUSTER_ID>/values-image.yaml` | 이미지 digest. CI 게시 단계만 쓴다 |

- 앱: `portal-api`, `portal-web` (소스 `telos-portal`, 앱마다 Jenkinsfile). 배포 대상은 Management 클러스터 `mgmt` 다. 로컬 프로필 주소는 `https://portal.telos.internal`.
- 앱 `portal-provisioner`: 클러스터 안 프로비저너(계획 provisioner-in-cluster). portal-api 와 같은 이미지(빌드·Jenkins Job 은 portal-api 하나, `source` 없음), nhncloud `mgmt-kr1` 만, 사용자 라우트 없음. portal-api 빌드의 게시 단계가 두 앱 `values-image.yaml` 을 같은 digest 로 갱신한다.
- 앱 `cert-manager-webhook-dnsplus`: DNS-01 솔버의 **빌드 전용 앱**(ADR 0025). 소스 `telos-platform`, `environments: []`·`autoDeploy: false` 라 Application·네임스페이스·values 가 없다. Jenkins Job `platform/cert-manager-webhook-dnsplus` 의 Mirror 단계가 GHCR 로 복사하고, 배포는 `telos-gitops/clusters/mgmt-kr1/cert-manager-webhook-dnsplus` 가 GHCR digest 로 한다.
- 앱 네임스페이스·인가 정책 ConfigMap·비밀값 스토어·서명 검증은 `telos-gitops/clusters/mgmt/portal` 에 있다. 작업 규칙은 [CLAUDE.md](CLAUDE.md).
- 바꾸는 방법은 PR 이다. Argo CD 는 이 저장소 main 을 읽는다.
- Secret 값을 넣지 않는다. ExternalSecret 참조만 둔다.
