# 종속 프로젝트 동기화

사용자 요구(2026-10-21): samkill-ui 변경이 이를 호출하거나 참고한 세 프로젝트에 영향을 주면 해당 부분도 수정한다. 원본만 커밋하고 후속 프로젝트를 놓치지 않는다.

## 관리 대상

| 프로젝트 | 확인한 관계 | 변경 시 확인할 실제 사용처 |
|---|---|---|
| [samkill-pdp-design](https://github.com/safethecode/samkill-pdp-design) | samkill-ui의 PDP 라우팅, 분해/검수 스킬 복사본, PDP 전용 제작 절차 | `skills/pdp-design/`, `skills/samkill-reference-decompose/`, `skills/samkill-reference-review/`, README·DESIGN, 별도 개인 pdp-design 설치본 |
| [qwen3.6-35b-a3b-coding-samkill-ui](https://github.com/safethecode/qwen3.6-35b-a3b-coding-samkill-ui) | 8개 공통 스킬을 guide.md로 가공한 스냅샷과 로컬 Qwen 실행 계약 | `skills/qwen-samkill-ui/`, `scripts/skill-context.mjs`의 실제 전달 경로, AGENTS·UPSTREAM·출처 해시, 설치기 소비 경로 |
| [samkill-goodnotes-diary](https://github.com/safethecode/samkill-goodnotes-diary) | samkill-reference-decompose 사용 기록과 자체 PDF 조사·분해·제작·검수에 반영한 원칙 | `skills/samkill-goodnotes-design/`의 해당 본문/참고 기준, DESIGN·README·맥락 기록 |

프로젝트는 각각 별도 저장소다. 개인 설치본과 저장소 원본, 과거 실험 산출물을 구별한다. 찾을 수 없는 프로젝트는 접근 가능 여부를 확인하고 남은 일로 기록한다. 수정 권한을 푸시·배포·새 설치 권한으로 확대하지 않는다.

## 변경 시 수행

1. 원본의 변경 경로·이전/현재 커밋과 변경 의미를 확인한다. 각 대상의 AGENTS·DESIGN·관련 맥락, Git 상태와 해당 사용처를 읽는다.
2. 직접 호출, 복사, 변환, 원칙만 반영한 관계를 실제 파일로 대조한다. 변경에 영향받는 진입점·필수 참고 기준·활성 프롬프트를 수정한다. 원칙 반영은 제품별 단계에 대응하고 모든 스킬의 일괄 복사로 바꾸지 않는다.
3. 기존 사용자 요구·제품별 예외와 과거 실패를 보존한다. 과거 출력이나 고정 해시·설치 영수증을 조용히 덮어쓰지 않는다. 이번에 새 설치/릴리스하지 않은 복사본은 자동 최신화됐다고 하지 않는다.
4. 문서·링크·메타데이터와 실제 전달 경로를 검사한다. 코드·판독기 변경 시 해당 프로젝트 검사를 실행한다. 문서 검사로 제품 렌더·행동·실기기 게이트를 통과시키지 않는다.
5. 원본 버전, 실제 수정 경로, 대상 커밋, 설치본 대조, 검증·미실행과 후속 작업을 기록한다. 목적별 커밋에서 기존 무관한 변경을 제외하고 현재 승인 범위로만 원격에 반영한다.

## 2026-10-21 실행 순서 반영

원본 기준 커밋은 `ad3f8110df2522d72150831e99429744861ce8a5`다. `uibowl-research → reference-decompose → reference-to-ui → reference-review` 순서, 단계별 기존 자료 재사용, 검색만·국소 수정·접근 실패의 범위를 다뤘다.

- PDP: 실제 전용 진입점과 Gen 인계에 원본 확인 → 분해 → 콘셉트/Gen → 렌더 비교를 반영했다. 상품 조사에 UIbowl을 강제하지 않았다. 이번에 변경한 원본3개 파일은 PDP 복사본에 없으므로 전체 스킬 묶음을 추가하지 않았다. 기존 분해/검수 복사본 전체가 최신이라는 인증은 아니다. 기록은 대상 `docs/upstream-sync.md`다.
- Qwen: 원본3개 파일의 기존 변환 바이트를 확인한 뒤 갱신하고 source/adapted SHA-256을 남겼다. 로컬 진입점과 모든 direct stage/컴포넌트에 실제 전달하는 `decomposed-layout.md`도 맞췄다. 기존 가이드 전달 코드·로컬 Python 잠금 방식은 보존했다. 기록은 대상 `UPSTREAM.md`, `docs/upstream-sync-20261021.md`, `evals/results/upstream-20261021/sync.json`이다.
- Goodnotes: 직접 호출/복사본은 없고 자체 조사·분해 절차가 원칙을 반영한다. 진입점에 단계별 재사용·부재 구분을 명시하고 PDF 전용 의미와 최신 빈 서식 요구를 보존했다. 기존 PDF·고정 해시·설치 릴리스를 바꾸지 않았다. 기록은 대상 `docs/context/upstream-sync-2026-10-21.md`다.

DOWNSTREAM-SYNC-01 수동 대조: 세 관계를 실제 파일에서 구별했고, upstream 버전 문서만 수정하는 데서 끝내지 않고 각 활성 진입점·공통 프롬프트의 해당 부분을 수정했다. 제품별 기존 출력은 그대로 두었다. 신규 UI/PDF 품질 실험으로 확대하지 않는다.

| 대상 | 반영 커밋 | 실행한 검증 |
|---|---|---|
| 원본 실행 순서 | `ad3f811` | 2개 스킬 형식·YAML·스테이징 로컬 링크193개·공백 검사 |
| PDP | `9a9e387` | 프로젝트/개인 설치본 스킬 형식·로컬 링크25개·공백 검사, 개인 설치8파일 전체 바이트 일치 |
| Qwen | `bf372d7` | 스킬 형식·로컬 링크63개/앵커4개·3개 원본/가공 해시·공백 검사, Node213개와 Python게이트2개 |
| Goodnotes | `32bacde` | 스킬 형식·로컬 링크56개·공백 검사, PDF/엔진/설치 릴리스 변경 없음 |

Qwen 첫 Node 검사는 macOS 임시 폴더의 symlink/realpath 표기 차이로212/213이었다. 테스트를 바꾸지 않고 `TMPDIR=/private/tmp npm test`로 전체를 재실행해213/213을 확인했다. 첫 실패와 환경별 결과는 대상 `validation.json`에 보존했다. 실제 모델 생성·새 UI/PDF 렌더·시각/행동·Goodnotes 실기기 시험은 수행하지 않았다. 개인 samkill-ui/reference-to-ui는 원본 심볼릭 링크를, PDP는 이번에 갱신한 별도 복사본을 확인했다. 다른 프로젝트의 기존 외부 설치본까지 새로 설치/갱신한 것은 아니다.

세 대상은 모두 기존 origin/main보다1커밋 앞선 로컬 상태다. 이번 작업은 푸시하지 않았다. 원본의 기존 screen-spec·Round07/11·output 및 PDP의 기존 미추적 수집 파일은 커밋에서 제외했다.

## 후속 푸시 승인과 실제 반영

사용자가 같은 날 네 저장소의 푸시를 승인했다. 위 미푸시 상태는 승인 전 이력이다. samkill-ui는 `70b70ab`, Qwen은 `bf372d7`, Goodnotes는 `32bacde`까지 원격 main 반영을 확인했다.

PDP는 원격 `da89a39`에190개 선행 커밋이 있어 첫 푸시가 거절됐다. 기존 원격 이력과 이번 `9a9e387`을 `35595f7`로 충돌 없이 병합하고 승인·검증 기록을 추가한 `8944165`를 원격 main으로 푸시했다. 두 이력이 모두 최종 결과에 포함됨을 확인했다. 통합 후 스킬 형식·audit-links(missing없음)·변경 문서 링크28개(Git tree 기준)·공백을 검증했다. 추가된 원격 스킬 보완과 제품 기록은 보존했고 실제 상품 제작이나 새 품질 승인은 수행하지 않았다.

PDP의 원래 main 작업 폴더와 미추적 파일은 그대로이며 통합 반영본은 별도 worktree의 `codex/pdp-samkill-ui-sync` 브랜치다. 후속 작업은 원래 로컬 main을 최신 원격이라고 가정하지 말고 실제 브랜치·원격·사용처를 다시 확인한다. 앞선 개인 설치8파일 검증은 당시 버전의 결과이며 최신 원격 전체 패키지의 재설치를 뜻하지 않는다. 원본의 이번 푸시 결과 기록은 별도 문서 커밋으로 반영한다.

## 2026-10-22 수치 인계·원본 비교의 실행 검사

원본 기준은 `cde9efbc116bd6a64bb27020ee27c2a9294b84d1` 위의 **미커밋 작업 변경**이다. 신규 원본 커밋이나 원격 반영으로 기록하지 않는다. [yoch 재현과 검증](../evals/results/reference-evidence-2026-10-22/README.md), [검증 기록](../evals/results/reference-evidence-2026-10-22/validation.json)에 변경과 한계를 연결한다.

| 대상 | 실제 로컬 반영 | 검증·기록 |
|---|---|---|
| Qwen (`bf372d7` 위) | 가공 가이드6개·수치 helper·prepare/최종 check, 로컬 진입점·공통 전달 프롬프트·AGENTS. 기존 Windows/sidecar 잠금 보존 | 원본 회귀38개·Node213개·Python2개. `docs/upstream-sync-20261022.md`, `evals/results/reference-evidence-20261022/sync.json`에 원본/가공 해시 |
| PDP (`8944165` 위 통합 worktree) | 전용 Gen 인계·handoff, 기존 분해/검수의 관련 문단, 수치 helper·prepare/최종 check. 제품별 내용·플랫폼/동시기록 보존 | 원본 회귀38개·플랫폼/동시기록8개·audit-links missing없음. 대상 `docs/upstream-sync.md`, `docs/session-context.md` |
| Goodnotes (`32bacde` 위) | 자체 PDF 조사/분해·품질 검수와 전용 측정 안내, 독립 prepare helper. 앱75규칙과 최종 게이트를 PDF에 강제하지 않음 | prepare 유효/정성만/단위혼용3경우. `docs/context/upstream-sync-2026-10-22.md`. PDF·설치 릴리스·고정 영수증 변경 없음 |

개인 samkill-ui/reference-review 등은 원본 심볼릭 링크다. 별도 개인 pdp-design 복사본에는 이번 진입점/handoff 문단만 반영했고 최신 원격 패키지 전체를 설치하지 않았다. 신규 Goodnotes 설치는 하지 않았다. 생성 전 prepare는 작업 절차이며 모든 모델 추론을 자동 가로채는 기능이 아니다. Qwen/PDP의 기존 최종 check는 갱신한 판독기를 사용한다.

세 대상과 원본 모두 이번 변경은 로컬 상태이며 커밋·푸시하지 않았다. 새 모델 추론·제품 렌더/행동·PDF/실기기 검증으로 확대하지 않는다. yoch의 진행 중인 교정 코드는 읽기 전용으로 확인했고 수정하지 않았다.

### 2026-10-22 후속 승인과 원격 반영 결과

사용자가 위 네 저장소의 커밋·푸시를 승인했다. 미커밋/미푸시 표기는 승인 전 이력이며, 다음 구현 커밋이 실제 원격 main과 일치함을 확인했다.

| 저장소 | 원격에서 확인한 구현 커밋 |
|---|---|
| samkill-ui | `3b7ed67a994572b226601157a0114e78f924840d` |
| qwen3.6-35b-a3b-coding-samkill-ui | `f0534280739fea6cbbc3224b4836af940d427c5e` |
| samkill-pdp-design | `eb3b4361a40045449b06c31d2c7d279f7f4b9ddf` |
| samkill-goodnotes-diary | `41f3a65182348ba25cb0899025a7eb656c6f960c` |

원본은43개 파일에서 해당 문단만 분리했고, Qwen14/PDP10/Goodnotes6개 파일을 커밋했다. 원본/가공 해시8개를 원본 구현 커밋3b7ed67과 다시 대조했고 종속 문서의 출처를 연결했다. 스테이징 링크·앵커·공백 확인도 통과했다. PDP 전체69개 검사를 canonical TMPDIR에서 통과했으며 초기 sparse/경로 실패와 재실행 조건을 [원격·검증 기록](../evals/results/reference-evidence-2026-10-22/push-result.json)에 보존했다. 원본의 이 결과 문서는 후속 문서 커밋으로 반영한다.

## 2026-10-23 확장 JSON·raw·해석 전달

사용자가 좌표·HEX/alpha·레이아웃 관계를 확장 JSON으로 전달하고 전체 raw·받은 쪽 해석·핵심 화면 비교를 연결하도록 요청하고 이번 범위의 계속 커밋·푸시를 승인했다. 원본 기준은 `4333970` 이후 변경이며 구현 커밋은 확정 후 연결한다. [실행 결과](../evals/results/decomposition-json-2026-10-23/README.md)에 실제 검증과 한계를 기록한다.

- Qwen: 바뀐 guide/참고 기준·합성 예제와 helper를 가공해 반영한다. 로컬 진입점·AGENTS·실제 전달되는 decomposed-layout에 export payload를 REFERENCE.md/공유 component 입력으로 넣도록 명시했다. 전체 runner가 파일 이름만 보고 자동 로드/추론을 감시한다고 주장하지 않는다. 기존 Windows/sidecar 잠금은 보존한다. 루트 DESIGN은 도구 범위로 추가한다.
- PDP: 기존 제품별 스킬 차이를 보존한 문단 패치, Gen/learning-input freeze의 실제 payload·원문·첫 출력 비교와 최종 소비 기록, helper와 예제를 반영한다. 개인 설치에는 이번2문단만 추가한다. 기존 상품/팔레트·원래 checkout·수집 파일은 그대로다.
- Goodnotes: 앱75게이트를 들여오지 않고 PDF 전용 인계/해석·HEX/좌표계·원문/확장·대표면의 첫 비교/최종 G2/G5 처리 기록으로 대응한다. 독립 helper와 예제는 같고 새 PDF·릴리스·개인 설치를 만들지 않는다.

원본/Qwen/PDP는각60개 회귀, Goodnotes는14개 분해/export 검사, 기존 Qwen213/2개·PDP69개를 통과했다. 구조 검증으로 실제 모델 이해도·상품/PDF 품질을 승인하지 않는다. 출처 해시·반영 커밋·원격 결과는 후속 기록으로 확정한다.

### 2026-10-23 커밋·푸시와 원격 확인

위 검증된 변경은 원본28파일·Qwen22·PDP17·Goodnotes12파일로 분리 커밋했고 다음 원격 main 해시와 일치함을 확인했다.

| 저장소 | 확인한 구현/통합 커밋 |
|---|---|
| samkill-ui | `5ed255f4c803c2270fb920045edd023fa7a0b0de` |
| qwen3.6-35b-a3b-coding-samkill-ui | `b0b00042c3abd74bbb2cad8b2341760f00e399d0` |
| samkill-pdp-design | `13689ad9630873adc28344f0b55cb6103fd9ffce` |
| samkill-goodnotes-diary | `809ab4c7abe378a52d2cb272a58a68807ef87430` |

Goodnotes의 첫 푸시는 원격2353cf4에15개 선행 커밋이 있어 거절됐다. 이번aa5f734와 원격을2421960으로 충돌 없이 병합하고 새 reconstruction-loop에도 인계를 연결한809ab4c를 푸시했다. 두 기존 이력을 보존했고 병합 후 helper14개·스킬 형식/문서 연결을 다시 확인했다. 기존 수집/재현/PDF·실패·소스 픽셀 비공개 기준을 새 승인으로 바꾸지 않았다. [전체 원격·검사 기록](../evals/results/decomposition-json-2026-10-23/push-result.json)에 연결한다. 이 결과 기록은 원본의 후속 문서 커밋으로 반영한다.


## 2026-11-11 한국어 스킬 설명의 종속 반영

원본 설명 변경은 `54879dcc869eacccb22a68b79d397e6c32f88c99`이며 SKILL.md의 description8개와 분해 UI 메타데이터를 한국어로 제공한다. 이름·본문·정책·판독기는 보존했다. Qwen은8개 guide 헤더와 분해 UI 메타데이터를 `75c193b4d3188ede080851d7cfd8f1f8d524dcf9`에, PDP는 분해/리뷰 헤더와 분해 UI 메타데이터를 `a4d36fb112ccb51b415cca9d0d02bf11db54210a`에 반영하고 각 원격 main 해시와 일치함을 확인했다. Goodnotes는 자체 PDF 절차에 원칙을 반영하는 관계이며 해당8개 설명 복사본과 바뀐 본문이 없어 이번 언어 변경의 수정 대상이 없다.

원본8개/PDP2개 스킬 형식,8개 frontmatter·UI YAML·본문/이름 불변·개인 심볼릭 링크, Qwen8개 가공 헤더/본문 불변·복사한 UI 바이트, 새 문서 링크와 세 저장소 공백을 검사했다. 기존 사용자 작업·DS_Store·PDP 원래 main과 수집 HTML은 보존했다. 새 sparse worktree에서 PDP 메타데이터만 반영했으며 상품 생성·전체 suite·Qwen 추론·현재 앱의 실제 스킬 선택 UI/캐시 갱신은 미검증이다. [검증](../evals/results/korean-skill-descriptions-2026-11-11.json)·[실제 원격 해시](../evals/results/korean-skill-descriptions-2026-11-11-push.json).


## 2026-11-11 Samkill 호출 namespace 동기화

사용자가 영문 Samkill 표시 제목·한국어 설명·samkill- 호출 ID와 다른 스킬의 참조까지 갱신하도록 요청했다. [이름 대응](skill-namespace-migration.md)과 [검증](../evals/results/samkill-skill-namespace-2026-11-11.json)에 범위/실패/한계를 남긴다. Qwen 가공 guide와 실제 loader, PDP 부분 복사본/의존 lock·전용 진입점, Goodnotes 호출을 반영한다. 별도 화면설계서 기술 참조와 개인 PDP 호출도 포함하며 제품별 내용·과거 증거·설치 범위를 보존한다. 원본 구현 커밋을 확정한 뒤 각 대상의 현재 반영 기록과 해시를 연결한다. 이 기록은 커밋 전 상태이며 실제 원격 결과는 후속 receipt로 구별한다.


### 2026-11-11 namespace 원격 확정

| 대상 | 실제 구현/통합 커밋 |
|---|---|
| 원본 | `db236d3ffc14c99165616170b5f179a42f1307bb` |
| Qwen | `e5569ab7d3f3816a12eeca0b73a85c4b3f48eb10` |
| PDP | `3ebb7bef89d7a099ac3e853ebb3185e844e0ab79` |
| Goodnotes | `8818883b09b9aead0f4bd771cdb5159a819c7092` |
| 별도 화면설계서 | `c677ba38712c71ef152dd25bc2d333c53b85bdbc` |

각 원격 main 해시와 일치함을 확인했다. Goodnotes는 선행195개 커밋을 병합하고 이미 workflow 목록을 제거한 최신 진입점을 그대로 보존했다. 삭제된 예전 문단을 새 이름으로 복원하지 않았으며 최종 활성 참조에는 예전 호출이 없다. 개인 연결/설치의 해당 호출도 반영했고 전체 패키지 신규 설치로 확대하지 않았다. [원격·검사·기존 실패와 보존 범위](../evals/results/samkill-skill-namespace-2026-11-11-push.json)를 따른다. 이 결과 기록은 후속 문서 커밋으로 반영한다.

## 2026-11-24 와이어프레임 기준 반영

사용자는 앞선 UI 교정의 재사용과 커밋을 요청했다. 원본은 `3f073a5cf9de8edca5a9f49330b3d15ce0b982b6`이다. 웹·앱 와이어프레임의 구체적인 대상·선택·현재값·조작·행동 결과와 실제 정적 렌더 확인을 공통 진입점·설계·리뷰에 연결했다. 상세 [검증 기록](../evals/results/wireframe-specificity-2026-11-24.md)은 문구 표본, 실제 도식과 회귀 검사를 구별한다.

| 대상 | 실제 반영과 로컬 커밋 | 확인 범위 |
|---|---|---|
| Qwen | `58a4f1ddf8336c5bb22c292182e03245ef7f580c` / 가공 guide 3개·새 참고 기준, 로컬 진입점과 실제 공유 입력 | 원본/가공 4파일 해시 고정. context/contract 6개 통과. 기본 임시 경로 실행의 5/6은 macOS 경로 차이이며 canonical TMPDIR에서 테스트 수정 없이 6/6. 75개 규칙 보존. 새 추론 미실행 |
| 별도 화면설계서 | `5efd86dc9c8e567c7bc35e8c7fa7a73b3dbab7a2` / 목적별 표·기능 개요 제목, 구체 도식과 조건부 전송 기준, 생성기 | 108개 검사, 독립 좌석 예약 JSON·PDF 2쪽과 전체 렌더 판독. 앱 동작·새 원격 전송 미검증. 비공개 본문·자산을 이 저장소에 복사하지 않음 |
| PDP | 수정 없음 / 로컬 원래 checkout `9a9e387`, 추적 중인 origin/main `3ebb7be`의 활성 진입점과 부분 복사본 확인 | 상품 상세 이미지 제작이며 일반 앱 UI는 별도 범위. 바뀐 앱 와이어프레임 호출의 활성 소비처가 없어 새 계약을 강제하지 않음. 원래 checkout·수집 HTML·개인 설치본 유지 |
| Goodnotes | 수정 없음 / 현재 빈 서식 설계와 자체 PDF 절차 확인 | 가상 작성 내용을 채우지 않는 사용자 요구 유지. 바뀐 앱 와이어프레임 호출·공통 구현 guide 복사본이 없어 새 계약을 강제하지 않음. 기존 PDF·설치·미커밋 파일 유지 |

개인 공통 3개·화면설계서 스킬의 심볼릭 링크는 이번 관리 원본을 가리킨다. 스킬 형식 5개, 활성 Markdown 로컬 링크 272개와 앵커 14개에서 누락이 없었다. 원문을 보존한 윤문 기록은 인용 당시 파일 기준의 상대 링크를 유지하므로 활성 문서 링크 검사와 구별했다. 원본 DESIGN/README/evals/cases와 기존 사용자 변경은 이번 커밋에서 제외했다. 기존 맥락 문서에는 이번 기록만 분리 반영했다.

위 해시는 로컬 커밋이며 원격 푸시를 수행하지 않았다. 전체 스냅샷 최신화, 현재 앱의 메뉴/캐시 갱신, 새 Qwen 추론이나 원본 UI 재현의 품질 승인을 주장하지 않는다.


## 2026-12-23 필수 UIbowl MCP 확인

원본은1477b3d 위의 미커밋 변경이다. 새 커밋으로 기록하지 않고 [정확한 작업 파일 해시·검증](../evals/results/uibowl-required-2026-12-23.json)으로 식별한다. 사용자는 samkill-ui의 실제 MCP 사용을 항상 수행하도록 요청했다. 충분한 brief·문구·국소 수정·리뷰도 관련 조회를 먼저 실행하고 같은 작업의 실제 근거만 재사용한다. 명시적인 검색 금지·접근 실패와 관리 작업의 적용 범위를 구별한다.

| 대상과 확인 버전 | 실제 영향·처리 |
|---|---|
| Qwen58a4f1d 위 로컬 변경 | 원본6개를 guide.md로 가공하고 진입점·AGENTS·운영 규칙·공유 decomposed-layout에 필수 호스트 조회와 실제 입력 전달을 반영했다. `docs/upstream-uibowl-20261223.md`, `evals/results/uibowl-required-20261223/sync.json`에 출처와 가공 해시를 남겼다. 기존 context/component8개 검사와6개 stage+component 실제 입력을 확인했다. |
| PDP 원격 main3ebb7be | 원래 checkout9a9e387과 미추적 수집 HTML은 보존하고 동기화 브랜치의 Git 객체를 읽었다. 원격 main도3ebb7be와 같음을 확인했다. 바뀐 통합/조사/설계 SKILL 복사본은 없고 research의 component-anatomy만 부분 참조한다. 상품 원본 조사에 앱 MCP를 강제하지 않는 기존 제품 범위를 유지한다. 수정·설치·커밋 없음. |
| Goodnotes3990679 | 현재 진입점·조사/분해·기존 대응 기록을 확인했다. 공통 통합 스킬을 호출/복사하지 않고 PDF용 자체 조사 경로를 사용한다. 이번 규칙을 앱 UI 작업에 한정해 기존 PDF 계약·실패·릴리스/설치본을 보존한다. 수정·커밋 없음. |

개인 samkill-ui와 조사/설계 스킬 연결은 원본을 가리킨다. Qwen 프로젝트 설치본의 새 설치나 자동 갱신을 수행하지 않았으며 원본/Qwen 모두 이번 커밋·푸시는 실행하지 않았다. 메타데이터/지침은 실행 근거를 요구하지만 런타임 도구 호출 강제기를 추가하지 않는다. 독립 검증과 실제 한계는 원본 평가 기록에 남긴다.


### 2026-12-23 커밋·푸시 승인

사용자가 이번 원본/Qwen 변경을 커밋·푸시하도록 승인했다. 앞의 미커밋/미푸시 표기는 승인 전 이력이며, 검증된 원본 구현 커밋을 먼저 확정한 뒤 Qwen manifest의 source_revision과 해시를 연결한다. 실제 반영 결과는 후속 기록으로 확정한다. PDP/Goodnotes는 이번 변경에 수정 영향이 없어 별도 커밋을 만들지 않는다.


### 2026-12-23 원격 해시 확정

원본 구현 `d4294d2739fda0afbf2f17496e66ed1f047e2821`와 Qwen `89c243a52018ca72143ca5234ce3d2751e9171f8`가 각 원격 main과 일치함을 확인했다. Qwen의 현재 source_revision과6개 가공 파일의 출처는 이 원본 커밋으로 확정했다. 원본13/Qwen14파일을 분리 커밋했고 기존 사용자 파일과 영향 없는 PDP/Goodnotes는 보존했다. 초기 GitHub 이메일 보호 거절과 no-reply 수정·재검증·최종 결과는 [푸시 기록](../evals/results/uibowl-required-2026-12-23-push.json)을 따른다. 이전 미커밋/미푸시 표기는 승인 전 이력이다. 이 결과 기록은 원본의 별도 문서 커밋으로 반영한다.
