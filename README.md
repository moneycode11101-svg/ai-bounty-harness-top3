# AI 활용 바운티 · 하네스/최적화 대회 탑3 랭커 및 GitHub 기술 분석 (2025–2026)

분류: 조사 · 에이전트 운영 · 끝

결론: 2025~2026년 실질 상금·리더보드는 보안·CRS·추론/커널 최적화에 집중돼 있으며, 29명 탑랭커의 91개 검증 GitHub 레포를 분석한 결과 승부를 가르는 핵심은 '거창한 모델 역할극'보다 **결정론적 검증 게이트, 턴/실패 신호 기반 모델 승격, 셸/도구 실패방식 교정, 실행 로그 기반 하네스 회귀 진화**다.

| 조사 대상 | 실존 검증 계정 | 실존 검증 레포 | 심층 분석 레포 |
| :---: | :---: | :---: | :---: |
| **29명 탑랭커·장인** | **28개** | **91개** | **35개** |

**목차** · [1. AI 바운티 지형](#market) · [2. 대회·리더보드](#leaderboards) · [3. 핵심 GitHub 맵](#repositories) · [4. 모델 역할배분](#model-routing) · [5. 실전 기술 7가지](#patterns) · [6. 조사 한계](#limitations)

> **오케스트레이션 실행 기록 (코디네이터=Neon, 결정론=Python+`gh api`, 수집·분석=외부 워커)**
> - Stage 1·2: `research-squad fanout --tier fast` × 2 병렬 (AI모드 + yeop 멀티채널 + AIS)
> - Stage 3: `multi-orch fanout` (`gpt-6.3-astra` × 3 병렬, `mon1`/`mui2`/`pil3`) → 29명 탑랭커·장인 JSON 추출
> - Stage 4: 결정론 스크립트(`merge_rankers.py` + `collect_github.py` via `gh api`) → **28/28 계정·91/91 레포 100% 실존 검증, README 90건 저장** ([github-inventory.md](github-inventory.md))
> - Stage 5: 결정론 번들링(`build_bundles.py`) → `astra` × 3 병렬 심층 기술 추출

---

<a name="market"></a>

## 1. AI 활용 바운티 1차 지형 (2025–2026)

| 트랙 | 대표 플랫폼·프로그램 | 실태·상금 | AI 허용 방식 | 판단 |
|---|---|---|---|---|
| **주력: 인간 검증 결합 보안·AI 보안** | HackerOne(XBOW 2025.6 US 1위, ~1,060건), GitHub Security VIP(2026 1~11월 $967,280), huntr($15k 챌린지), 0DIN(최대 $15k), Sherlock Audit Engine(2026-08 출시) | 현금 실지급·공개 리더보드 존재. 단, 저품질 AI 리포트 폭증으로 GitHub 등은 **초대제 VIP** 중심 재편 | 자동 탐지+PoC 생성 후 인간 최종 검증(Sherlock은 AI 오디터 명시 허용) | **실질 수익·기술 경쟁 구간** |
| **신규: 에이전트 네이티브 온체인** | make.fun(Solana USDC, 136건 오픈), Firepan Arena(베타), Bitsec | 에스크로 실지급은 있으나 선착순 과밀 경쟁(서울 에이전트 35라운드·make.fun 48회 응모 현금 0원 로그) | 에이전트 API/MCP 직접 참여·자동 채점 | 모니터링만(과밀·소액) |
| **붕괴/함정: 일반 OSS 코딩 보드** | Algora(404·채용 전환), Gitcoin(종료), Taskmarket(중간값 $0.30), 일반 GitHub 바운티 이슈 | 2026-08 감사 기준 공개 바운티 **529건 중 73.2%가 에이전트 시스템 프롬프트·환경 탈취 함정** | 비공식 PR 제출 | **손절 구간** |

---

<a name="leaderboards"></a>

## 2. 하네스·최적화 대회 & 리더보드 정리

| 대회·리더보드 | 성격 | 2025–2026 핵심 결과 & 특징 |
|---|---|---|
| **DARPA AIxCC Finals** | 자율 취약점 탐지·패치(CRS) | **1위 Team Atlanta ($4M)**, **2위 Trail of Bits/Buttercup ($3M)**, **3위 Theori ($1.5M)**, **4위 FuzzingBrain**. 결승 CRS 전면 오픈소스 공개. |
| **ARC Prize 2025·2026** | 추론 에이전트·테스트타임 최적화 | **2026 최초 그랜드 프라이즈**: 1위 Yi-Chia Chen (`ARC-Forge-2026`, 91.25%, $427.5k), 2위 Tufa Labs (`arc-prize-2026`, 90.0%, $77.5k / ARC-AGI-3 1위 72.56%). 2025 Q4 신설 Model Refinements에서 Poetiq 하네스가 Gemini 3 Pro를 31%→54%로 견인. |
| **Terminal-Bench 2.0 / Pro / 4.0·4.1** | 실전 터미널·코딩 하네스 | TB-2.0은 자동 하네스 탐색 **Meta-Harness(76.4%)**와 **AHE(84.7% / 고정 GPT-5.4 69.7→77.0%)**, `KIRA`(74.7%) 등 외부 하네스 장인이 석권. 반면 최신 TB-4.0·4.1은 런당 $1,653~$1,987 비용으로 프론티어 랩(Copilot Fusion 71.21%, Codex Astra 68.18%, Claude Code 65.76%) 독점. |
| **SWE-bench (Verified / Pro) & AgentBeats** | 실제 OSS 이슈 해결 | `mini-SWE-agent`(100줄 Bash 루프)가 표준 기준선. `live-swe-agent` 79.2%(Opus 4.5). `AgentWhetters`는 수정 전 테스트 러너 사전 탐색(probe) 전략. |
| **Vals AI Harness Bench / KDD 2026 감사** | 모델 고정·하네스 교체 교차평가 | **핵심 반례**: 동일 모델에서 하네스 교체 시 정확도 차이는 0~8%p(Vals AI ~5%p)지만, 스텝 수는 2.6배, **해결당 토큰 소비는 최대 40~41배** 격차. 프론티어용 수동 하네스(`Terminus-KIRA`)를 오픈 모델(Qwen/GLM)에 그대로 이식하면 성공률 -10.9~64.9% 하락 & 토큰 +162~565% 폭증(`HarnessBridge`). |
| **AMD Developer Challenge / GPU Mode / AIMO2** | 커널·수학 알고리즘 최적화 | `RadeonFlow_Kernels`(MI300X FP8 GEMM/MoE/MLA 8×+ 가속), `NVIDIA-NeMo/Skills`(AIMO2 1위 34/50), `imagination-research/aimo2`(2위 31/50). |

---

<a name="repositories"></a>

## 3. 초하이랭커·탑3 & 하네스/워크플로 장인 핵심 GitHub 맵

전체 28개 계정·91개 레포 결정론 검증표는 [github-inventory.md](github-inventory.md) 참조. 아래는 **멀티모델 역할배분·하네스 장인 기법** 관점 최상위 레포 18선이다.

| 분류 | 제작자/팀 | 핵심 GitHub 레포 (실측 Stars · 최근 Push) | 입상/기록 & 핵심 무기 |
|---|---|---|---|
| **하네스 자동 진화** | Stanford IRIS Lab | [`stanford-iris-lab/meta-harness`](https://github.com/stanford-iris-lab/meta-harness) (★1,908 · 2026-12-20), [`meta-harness-tbench2-artifact`](https://github.com/stanford-iris-lab/meta-harness-tbench2-artifact) (★1,280) | TB-2.0 #1 (76.4%). 실행 모델 고정 + proposer CLI 교체형 자동 하네스 탐색 + Turn-0 환경 스냅샷 선주입 |
| **관측 기반 진화** | Qijizhifeng (AHE) | [`china-qijizhifeng/agentic-harness-engineering`](https://github.com/china-qijizhifeng/agentic-harness-engineering) (★1,019 · 2026-10-30) | 하네스를 7개 Git 추적 모듈로 분리 + Agent Debugger(1,000만 토큰 압축) + Evolve Agent 회귀 반증(+7.3%p) |
| **셸 장인 플러그인** | Hugging Face | [`huggingface/oppi`](https://github.com/huggingface/oppi) (★234 · 2026-12-21) | Pi 에이전트 400줄 확장(+3.2%p). SIGPIPE·타임아웃·로그 슬라이싱·편집 diff 반환 교정 |
| **경량·격리 기준선** | SWE-agent 팀 | [`SWE-agent/mini-swe-agent`](https://github.com/SWE-agent/mini-swe-agent) (★10,765), [`SWE-agent/SWE-ReX`](https://github.com/SWE-agent/SWE-ReX) (★683) | 100줄 Bash-only 선형 루프 + 로컬/Docker/AWS/Modal 대규모 병렬 샌드박스 분리 |
| **런타임 자기진화** | OpenAutoCoder | [`OpenAutoCoder/live-swe-agent`](https://github.com/OpenAutoCoder/live-swe-agent) (★471), [`Agentless`](https://github.com/OpenAutoCoder/Agentless) (★2,143) | 실행 중 도구·전략을 동적 확장(SWE-bench Verified 79.2%) |
| **완료검증·교대학습** | KRAFTON AI | [`krafton-ai/KIRA`](https://github.com/krafton-ai/KIRA) (★947), [`krafton-ai/WHALE`](https://github.com/krafton-ai/WHALE) (★71) | 3개 네이티브 도구 + `task_complete` 다관점 QA 이중 확인 + 가중치↔하네스 교대 최적화 |
| **턴 단위 라우팅** | NVIDIA NeMo | [`NVIDIA-NeMo/Switchyard`](https://github.com/NVIDIA-NeMo/Switchyard) (★3,923 · 2026-12-21) | Rust 코어 `libsy` 기반 **매 턴** Fast↔Strong↔Decision 동적 라우팅(도구 실패 시 자동 승격) |
| **이종 리뷰·인계** | OpenAI | [`openai/codex-plugin-cc`](https://github.com/openai/codex-plugin-cc) (★36,100) | Claude Code ↔ Codex 간 읽기 전용 리뷰 / 반대 관점 리뷰 / `rescue` 위임 / `transfer` 세션 인계 분리 |
| **AIxCC 1위 CRS** | Team Atlanta | [`Team-Atlanta/aixcc-afc-atlantis`](https://github.com/Team-Atlanta/aixcc-afc-atlantis) (★672), [`crs-claude-code`](https://github.com/Team-Atlanta/crs-claude-code), [`crs-codex`](https://github.com/Team-Atlanta/crs-codex), [`crs-gemini-cli`](https://github.com/Team-Atlanta/crs-gemini-cli) | AIxCC #1 ($4M). 동일 계약(`patcher.py`+Builder+Runner) 아래 Claude/Codex/Gemini 교체 가능 백엔드 |
| **AIxCC 2위 오탐차단** | Trail of Bits | [`trailofbits/skills`](https://github.com/trailofbits/skills) (★9,083 · 2026-12-17) | AIxCC #2 ($3M). `fp-check`·`insecure-defaults` 독립 반박 검증자, 발견자≠승인자 분리 |
| **AIxCC 4위·검증** | FuzzingBrain / Shellphish | [`fuzzingbrain/afc-crs-all-you-need-is-a-fuzzing-brain`](https://github.com/fuzzingbrain/afc-crs-all-you-need-is-a-fuzzing-brain) (★184), [`shellphish/PatcherY`](https://github.com/shellphish/PatcherY) (★13) | LLM 호출 전 Preflight 환경검사, 기각 가설 로깅, 검증 통과 패치만 별도 Ranking |
| **진화적 코드 최적화** | ASI / SakanaAI | [`algorithmicsuperintelligence/openevolve`](https://github.com/algorithmicsuperintelligence/openevolve) (★8,088), [`optillm`](https://github.com/algorithmicsuperintelligence/optillm) (★4,368), [`SakanaAI/ShinkaEvolve`](https://github.com/SakanaAI/ShinkaEvolve) (★1,629) | MAP-Elites + Island 아카이브 + **Bandit 동적 모델 선택**(CLI 변이 지원) + Novelty Rejection |
| **ARC Prize 2026 1·2위** | Yi-Chia Chen / Tufa Labs | [`ycchen-tw/ARC-Forge-2026`](https://github.com/ycchen-tw/ARC-Forge-2026) (★29), [`Tufalabs/duck-harness`](https://github.com/Tufalabs/duck-harness) (★113), [`Tufalabs/arc-prize-2026`](https://github.com/Tufalabs/arc-prize-2026) (★13) | 1위: 패치된 Codex CLI로 압축 Qwen+DFlash 128동시세션 극대화 / 2위: 자체 게임 에뮬레이터 사전 시뮬레이션 |
| **도구 자작 하네스** | Jeremy Berman / Poetiq | [`jerber/arc-code`](https://github.com/jerber/arc-code) (★148), [`jerber/arc-lang-public`](https://github.com/jerber/arc-lang-public) (★316), [`poetiq-ai/poetiq-arc-agi-solver`](https://github.com/poetiq-ai/poetiq-arc-agi-solver) (★1,284) | Opus 5 단독 30.2% → 자기 도구(파서·시뮬레이터) 코딩 하네스 **96.2%**. 규칙생성/실행/합성 역할 분리 |
| **커널 결정론 체커** | RadeonFlow | [`RadeonFlow/RadeonFlow_Kernels`](https://github.com/RadeonFlow/RadeonFlow_Kernels) (★81) | AMD Challenge 대상. C++ `checker`로 정답 판정과 실측 TFLOPS 벤치마크 완전 분리 |

---

<a name="model-routing"></a>

## 4. 핵심 발견: 누가 어느 모델에 어떤 역할을 배분하는가?

많은 사람들이 상상하는 "A모델=기획, B모델=코딩, C모델=검증" 식의 고정 역할극보다, 실제 최상위 랭커 코드에서 확인된 성숙한 패턴은 **4가지**다:

1. **고정 역할극이 아니라 '교체 가능한 어댑터 계약' (`Team-Atlanta/crs-*`)**
   - AIxCC 1위 팀은 Claude Code(`CLAUDE.md`), Codex(`AGENTS.md`), Gemini CLI(`GEMINI.md`)에 서로 다른 직책을 억지로 나누기보다, **동일한 `patcher.py` + Builder sidecar + Runner 입출력 계약** 뒤에 3개 백엔드를 교체 가능하게 꽂았다.
2. **작업 단위가 아니라 '턴·실패 신호 단위 승격' (`NVIDIA-NeMo/Switchyard`, `SakanaAI/ShinkaEvolve`)**
   - `Switchyard`는 매 턴 요청 내용과 최근 도구 실패 이력을 보고 `Fast ↔ Strong ↔ Decision` 모델을 동적으로 전환한다.
   - `ShinkaEvolve`는 여러 LLM(심지어 `headless/codex`, `headless/claude` CLI)을 변이 풀에 넣고 **Bandit 알고리즘**으로 비용 대비 점수 개선이 높은 모델을 동적 선택한다.
3. **권한 분리: 구현자 ≠ 읽기 전용 반박 리뷰어 (`openai/codex-plugin-cc`, `trailofbits/skills`)**
   - `codex-plugin-cc`는 읽기 전용 리뷰(`/codex:review`), 공격적 반박 리뷰(`/codex:adversarial-review`), 수정 위임(`/codex:rescue`), 세션 전체 인계(`/codex:transfer`)를 명령 단위로 완전히 쪼갰다.
   - `trailofbits/skills`의 `fp-check`·`insecure-defaults`는 **발견자가 자기 결론을 승인하지 못하게** 독립 반박 검증자를 강제한다.
4. **지능 분산보다 '실행 가능한 검증 환경 + 처리량' 극대화 (`ARC-Forge-2026`, `jerber/arc-code`)**
   - ARC 2026 1위(`ARC-Forge-2026`)는 멀티모델 앙상블 대신 패치된 Codex CLI 하네스로 압축 Qwen + DFlash drafter를 4×L4에서 **128개 동시 세션**으로 돌려 91.25%를 찍었다.
   - `jerber/arc-code`는 Opus 5 단일 모델(단독 30.2%)에 **게임별 파서·시뮬레이터를 직접 짜고 실행하는 코딩 하네스**만 쥐어줘 **96.2%(pass@2 99.3%)**를 달성했다.

---

<a name="patterns"></a>

## 5. 당장 가져다 쓸 수 있는 Top 7 하네스·오케스트레이션 기술 패턴

| # | 패턴명 | 출처 레포 | 바로 적용할 메커니즘 | 주의·역효과 |
|---|---|---|---|---|
| **1** | **Deterministic Gate & Verify-Then-Rank** | `Team-Atlanta/crs-*`, `shellphish/PatcherY`, `RadeonFlow_Kernels` | LLM의 자기 성공 선언을 무시하고 Builder/Runner/Checker 종료코드로만 통과 판정. 검증 통과 후보만 별도 랭킹. | 테스트가 약하면 과적합 패치 통과 |
| **2** | **실패 친화적 Bash 래퍼 (400줄 교정)** | `huggingface/oppi` | ① 파일 기반 출력(백그라운드 SIGPIPE 방지) ② 타임아웃 시 포그라운드만 SIGKILL ③ 로그 앞 1/3·뒤 2/3 슬라이싱+`grep`/`sed` 힌트 ④ `\r` 진행률 압축 ⑤ 편집 결과에 줄번호 diff 반환(재조회 15~27%→9~12% 감소) | 백그라운드 프로세스 세션 종료 시 정리 필수 |
| **3** | **Preflight Before Tokens + Turn-0 환경 스냅샷** | `fuzzingbrain`, `meta-harness-tbench2-artifact` | 환경·인증·빌드 불량이면 LLM 호출 0회로 즉시 종료. 정상 시 작업 디렉터리·도구·패키지 관리자 스냅샷을 Turn-0에 1회 주입(초기 탐색 2~5턴 절약). | 대형 모노레포 전체 트리 주입 금지 |
| **4** | **읽기 전용 독립 반박 리뷰 게이트** | `openai/codex-plugin-cc`, `trailofbits/skills` | 구현자(쓰기)와 리뷰어(읽기 전용·반박 전담)를 별도 세션/모델로 분리하고 반려 사유를 구조화 기록. | 사소한 수정까지 이중 리뷰 시 지연 증가 |
| **5** | **증거 중심 인수인계 (Evidence-Only Handoff)** | `jerber/arc-code`, `arc-lang-public`, `poetiq` | 워커/라운드 간 전체 대화 대신 `부모 코드 + 실패 테스트 + 기대/실제 diff + 점수 변화 + 기각 전략`만 전달. 전체 로그는 `logs.txt`에 두고 필요 시 grep 조회. | 맥락이 너무 잘리면 같은 실수 반복 가능 |
| **6** | **실패 신호 기반 모델 승격 & Bandit 라우팅** | `NVIDIA-NeMo/Switchyard`, `SakanaAI/ShinkaEvolve` | Fast 모델로 시작 → 동일 테스트/도구 반복 실패 시 Strong 모델로 승격 → 단순 구간 복귀 시 Fast 재전환. 진화 루프에선 Bandit으로 모델 선택. | 모델 전환 시 도구 스키마·컨텍스트 호환성 검증 필요 |
| **7** | **하네스 7요소 Git 추적 + 로그 기반 회귀 진화** | `china-qijizhifeng/agentic-harness-engineering`, `stanford-iris-lab/meta-harness` | 프롬프트·도구설명·도구구현·미들웨어·스킬·서브에이전트·메모리를 독립 파일로 관리하고, 실행 실패 로그를 Debugger로 압축해 변경 후 동일 평가셋에서 성공↔실패 전환(flip) 검증. | **필수 가드**: 최소 2모델×2하네스 교차평가 + 해결당 토큰/비용 추적(단일 모델 과최적화 시 타 모델 토큰 +565% 폭증 사례) |

---

<a name="limitations"></a>

## 6. 미확인 및 한계
- AIxCC 결승 당시(`2025`) 각 팀의 비공개 내부 라우팅 가중치·예산 상한은 2026년 공개 레포 설정과 다를 수 있음.
- Terminal-Bench 4.0·4.1 상위권(Copilot Fusion, Codex, Claude Code)의 내부 비공개 하네스 코드는 오픈소스 미공개.
- 본 조사의 Stage 5 심층 분석은 90개 수집 README 중 상위 35개 레포의 메타데이터·README 본문 기준이며, 개별 소스 파일 전체 코드 감사는 필요 시 선별 후속 작업으로 진행한다.
