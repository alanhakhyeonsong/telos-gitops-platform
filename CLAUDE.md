# CLAUDE.md: telos-gitops-platform 작업 규칙

테넌트 `platform` 의 앱 배포 값 저장소다. 지금 앱은 Telos 포털(`portal-api`, `portal-web`)과 클러스터 안 프로비저너(`portal-provisioner`, portal-api 와 같은 이미지)다. Argo CD 가 main 을 읽어 Management(`mgmt`)에 자동 동기화하므로, **main 에 push 하면 바로 포털이 바뀐다.** 설계 원본은 `telos-platform/docs/design.md` §3.5, §3.11.5, §4.4 와 ADR 0012·0013·0014, 5-5 결정 D3·D4 다.

## 규칙

- 앱은 `apps/<app>/` 디렉토리 하나다. 네임스페이스는 `app-platform-<app>` 이고, 사용자 테넌트와 달리 프로비저너가 아니라 `telos-gitops/clusters/mgmt/portal` 이 만든다(라벨 purpose `portal`, restricted PSS, 쿼터, NetworkPolicy, pull robot). 새 앱을 넣으면 그 파일에도 네임스페이스를 더하고, 스토어 `openbao-portal` 의 조건(`clusters/mgmt/external-secrets`)에 네임스페이스를 더한다. 예외: 빌드 전용 앱(`environments: []`, 지금은 `cert-manager-webhook-dnsplus`)은 배포가 없어 네임스페이스·values 를 두지 않는다.
- 배포 대상은 Management 다. local 프로필 `mgmt`, nhncloud 프로필 `mgmt-kr1` (`telos-gitops/tenants/platform.yaml` 의 `deploy.targetClusters`, `app.yaml` 에 둘 다 적고 ApplicationSet 이 자기 프로필 것만 남긴다). 사용자 테넌트는 Management 를 쓸 수 없다.
- 프로필별 값(호스트 `portal.<도메인>`, 프로필 CA `TELOS_EXTRA_CA_FILE`, 런타임 조회 kubeconfig 가 든 `secrets.files` 목록 전체)은 `envs/<CLUSTER_ID>/values.yaml` 에 둔다. `secrets.files` 는 목록이라 공유 values 와 합쳐지지 않는다.
- 소스는 `telos-portal` 하나에서 앱 둘을 빌드한다. `app.yaml` 의 `source.jenkinsfile` 이 앱마다 다르다(`portal-app/Jenkinsfile`, `frontend/Jenkinsfile`). 프로비저너가 Jenkins Job `platform/<app>` 에 이 경로를 건다.
- `values-image.yaml` 은 CI 게시 단계만 쓴다. 사람이 고치지 않는다. 사람 파일에는 `image`, `trace`, `global` 키를 쓰지 않는다.
- values 키는 표준 앱 차트 `telos-app` 에 있는 것만 쓴다. 포털은 0.2.0 의 `config.existing`(인가 정책 ConfigMap `telos-portal-policy` 를 `/policy` 에)을 쓴다.
- 비밀값을 넣지 않는다. `secrets.*` 는 스토어 `openbao-portal`(OpenBao `kv/platform/portal/*`)을 가리키고, 파일 이름이 Spring 속성 이름이다(portal-api 프로필 `portal-mgmt`, configtree `/secrets`).
- `envs/mgmt/values.yaml` 의 `ca.crt` 는 프로필 CA 공개 인증서다(비밀값 아님). CA 를 다시 만들면 바꾼다.
- 이미지는 mgmt 의 `telos-verify-portal` 이 플랫폼 서명 키(OpenBao Transit `cosign-platform`)로 검증한다. 서명 없는 이미지는 뜨지 않는다.
- 롤백은 `git revert` 다(또는 포털 롤백 기능). 이력 재작성(force push)은 하지 않는다.
- 커밋·push 는 사용자가 요청할 때만 한다. 커밋 전에 `git config --show-origin user.email` 이 개인 메일인지 확인한다.

## 확인

```bash
cd ../telos-platform && source profiles/local/env.sh
# 차트는 telos-gitops 작업 사본의 같은 버전을 쓴다 (Harbor telos-charts 는 로그인이 필요하다)
helm template portal-api ../telos-gitops/charts/telos-app -n app-platform-portal-api \
  -f ../telos-gitops-platform/apps/portal-api/values.yaml \
  -f ../telos-gitops-platform/apps/portal-api/envs/mgmt/values.yaml \
  -f ../telos-gitops-platform/apps/portal-api/envs/mgmt/values-image.yaml \
  --set global.tenant=platform,global.app=portal-api,global.clusterId=mgmt,global.appsDomain=apps.telos.internal > /dev/null
kubectl --context telos-local-mgmt -n telos-argocd get application platform-portal-api-mgmt platform-portal-web-mgmt
curl --cacert "$TELOS_STATE_DIR/pki/ca.crt" -s -o /dev/null -w '%{http_code}\n' https://portal.telos.internal/api/me   # 401
```
