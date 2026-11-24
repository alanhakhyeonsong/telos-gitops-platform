# telos-gitops-platform

테넌트 `platform` 의 GitOps 저장소다 (telos-platform design.md §3.11.5, 5-5 D4). 플랫폼이 자기 앱(Telos 포털)을 사용자 앱과 같은 경로로 배포한다.

| 경로 | 내용 |
|---|---|
| `apps/<app>/app.yaml` | 앱 메타데이터 (표준 앱 차트 버전, 배포 대상 환경, 소스 저장소, Jenkinsfile 경로) |
| `apps/<app>/values.yaml` | 표준 앱 차트 values |
| `apps/<app>/envs/<CLUSTER_ID>/values.yaml` | 환경별 values |
| `apps/<app>/envs/<CLUSTER_ID>/values-image.yaml` | 이미지 digest. CI 게시 단계만 쓴다 |

- 앱: `portal-api`, `portal-web` (소스 `telos-portal`, 앱마다 Jenkinsfile). 배포 대상은 Management 클러스터 `mgmt` 다.
- 바꾸는 방법은 PR 이다. Argo CD 는 이 저장소 main 을 읽는다.
- Secret 값을 넣지 않는다. ExternalSecret 참조만 둔다.
