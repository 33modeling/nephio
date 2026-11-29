# nephio 소프트웨어 설계

Nephio is a Kubernetes-based automation platform for deploying and managing highly distributed, interconnected workloads such as 5G Network Functions, and the underlying infrastructure on which those workloads depend.


### 실행과 구성

`Makefile`, `krm-functions/configinject-fn/main.go`, `krm-functions/dnn-fn/main.go`, `krm-functions/gen-configmap-fn/main.go`, `krm-functions/gen-kustomize-res/main.go`, `krm-functions/interface-fn/main.go`, `krm-functions/ipam-fn/main.go`, `krm-functions/nad-fn/main.go`

### 코드에서 찾을 수 있는 동작

| 구현 위치 | 함수 또는 타입 |
|---|---|
| `krm-functions/configinject-fn/main.go` | `main` |
| `krm-functions/dnn-fn/main.go` | `main` |
| `krm-functions/gen-configmap-fn/main.go` | `main` |
| `krm-functions/gen-kustomize-res/main.go` | `main`, `Run`, `getNewKustObject`, `getExistingKustomization`, `getNonLocalConfig` |
| `krm-functions/interface-fn/main.go` | `main` |
| `krm-functions/ipam-fn/main.go` | `main` |
| `krm-functions/nad-fn/main.go` | `main` |

### 소스 배치

추적 파일이 있는 주요 경로는 `krm-functions/`, `operators/`, `controllers/`, `gitops-tools/`, `testing/`입니다.

### 변경 검증

관련 검사는 `controllers/pkg/cluster/capi/capi_test.go`, `controllers/pkg/cluster/cluster_test.go`, `controllers/pkg/git/gitea/giteaclient_test.go`, `controllers/pkg/git/github/githubclient_test.go`, `controllers/pkg/porch/condition/condition_test.go`, `controllers/pkg/porch/util/packagevariant_test.go`, `controllers/pkg/reconcilers/approval/delay_fuzz_test.go`에서 확인할 수 있습니다.

### 관련 프로젝트 문서

`CONTRIBUTING.md`, `krm-functions/lib/condkptsdk/design.md`, `krm-functions/lib/design.md`, `operators/focom-operator/docs/ARCHITECTURE.md`

### 적용 문서

- `CONTRIBUTING.md` (137행)

### 빌드와 입력 데이터

- 주요 추적 파일은 `controllers/pkg/go.mod`, `krm-functions/configinject-fn/go.mod`, `krm-functions/dnn-fn/go.mod`, `krm-functions/gen-configmap-fn/go.mod`, `krm-functions/gen-kustomize-res/go.mod`, `krm-functions/interface-fn/go.mod`, `krm-functions/ipam-fn/go.mod`, `krm-functions/lib/go.mod`, `krm-functions/configinject-fn/main.go`, `krm-functions/dnn-fn/main.go`, `krm-functions/gen-configmap-fn/main.go`, `krm-functions/gen-kustomize-res/golden_test.go`, `krm-functions/gen-kustomize-res/main.go`, `krm-functions/interface-fn/main.go`, `krm-functions/ipam-fn/main.go`, `krm-functions/nad-fn/main.go`입니다.

검토 기준 커밋은 `29a10c6b1a06d5334becb902d72a557be72d1112`입니다.
