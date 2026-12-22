# AI 대회 상위 랭커의 하네스 설계 전략

**2025–2026 AI 바운티 · 추론 · 코딩 에이전트 경쟁 분석**  
조사 기준 2026.12.22 · [조사 원문](report.md) · [GitHub 인벤토리](github-inventory.md)

> **좋은 모델을 여러 개 쓰는 것보다, 실패를 감지하고 검증을 통과할 때까지 효율적으로 다시 시도하는 구조가 중요하다.**  
> 상위 랭커들의 공개 프로젝트를 바탕으로 어디에 경쟁 기회가 있는지, 어떤 설계 패턴을 가져올 수 있는지 정리했다.

| 검증 계정 | 수집 저장소 | 심층 검토 | 적용 패턴 |
| :---: | :---: | :---: | :---: |
| **28개** | **91개** | **35개** | **7가지** |

*심층 검토는 저장소 메타데이터 및 README 중심. 아래 수치와 순위는 조사 원문 기준이다.*

## 01 · 어디에 기회가 있는가

| 경쟁 영역 | 조사에서 확인한 사례 | 판단 |
| --- | --- | --- |
| 보안·AI 보안 | HackerOne, GitHub Security VIP, huntr, 0DIN | **우선 탐색** — 허용 범위와 보상 조건 확인 필수 |
| 추론·하네스·커널 최적화 | ARC Prize, Terminal-Bench, SWE-bench, AMD Challenge | **기술 경쟁** — 객관적 평가·재현 가능한 성능 개선 |
| 에이전트 네이티브 바운티 | make.fun, Firepan Arena | 관찰 — 소액·선착순 과밀 경쟁 |
| 일반 OSS 코딩 바운티 | Taskmarket 등 | 후순위 — 낮은 보수, 악성 일감 위험 |

원문이 인용한 공개 바운티 조사에서는 529건 중 73.2%가 탈취 유도성 일감으로 분류됐다. 이 비율은 해당 표본에 한정되며, 대회 상금 역시 개인의 기대 수익을 의미하지 않는다.

## 02 · 누가 어떤 성과를 냈는가

| 대회 / 평가 | 대표 성과 | 참고할 공개 프로젝트 |
| --- | --- | --- |
| **DARPA AIxCC 2025** | 1위 Team Atlanta $4M · 2위 Trail of Bits $3M · 3위 Theori $1.5M | [Atlanta CRS](https://github.com/Team-Atlanta/aixcc-afc-atlantis) · [Buttercup](https://github.com/trailofbits) · [Theori](https://github.com/theori-io) |
| **ARC Prize 2026** | 1위 Yi-Chia Chen 91.25% · 2위 Tufa Labs 90.0% | [ARC-Forge](https://github.com/ycchen-tw/ARC-Forge-2026) · [Tufa](https://github.com/Tufalabs/arc-prize-2026) |
| **Terminal-Bench 2.0** | Meta-Harness 76.4% · AHE 84.7% 보고 | [Meta-Harness](https://github.com/stanford-iris-lab/meta-harness) · [AHE](https://github.com/china-qijizhifeng/agentic-harness-engineering) |
| **SWE-bench Verified** | live-swe-agent 79.2% 보고 | [live-swe-agent](https://github.com/OpenAutoCoder/live-swe-agent) · [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent) |
| **AMD Developer Challenge** | RadeonFlow 커널 최적화 사례 | [RadeonFlow Kernels](https://github.com/RadeonFlow/RadeonFlow_Kernels) |

*대회 순위와 프로젝트 자체 보고 성능을 구분했다. 모델·평가셋·예산이 다른 결과는 직접 비교할 수 없다.*

## 03 · 상위 팀에서 반복되는 설계 4가지

| 설계 원칙 | 실제 구현 아이디어 | 참고 코드 |
| --- | --- | --- |
| **모델은 교체 가능한 부품** | 동일한 입력·출력·검증 계약 뒤에 Claude, Codex, Gemini 등을 연결 | [Atlanta CRS 백엔드](https://github.com/Team-Atlanta/crs-codex) |
| **실패 신호에 따라 승격** | 고정 역할 분담 대신 반복 실패·추론 난이도에 따라 Fast → Strong 전환 | [Switchyard](https://github.com/NVIDIA-NeMo/Switchyard) · [ShinkaEvolve](https://github.com/SakanaAI/ShinkaEvolve) |
| **구현과 승인 권한 분리** | 작성 모델은 수정하고, 읽기 전용 리뷰어는 반례와 미충족 조건을 확인 | [Codex 플러그인](https://github.com/openai/codex-plugin-cc) · [Trail of Bits Skills](https://github.com/trailofbits/skills) |
| **직접 실행하는 검증 환경** | 파서·시뮬레이터·테스트를 통해 답을 추측하지 않고 확인 | [arc-code](https://github.com/jerber/arc-code) · [ARC-Forge](https://github.com/ycchen-tw/ARC-Forge-2026) |

## 04 · 가져다 쓸 하네스 구조

```mermaid
flowchart TD
    A["Preflight · 환경 점검"] --> B{"환경 정상?"}
    B -->|아니오| X["원인 기록 · 중단"]
    B -->|예| C["Fast · 작업 실행"]
    C --> D{"실제 테스트 통과?"}
    D -->|예| E["독립 검토 · 반례 확인"]
    E --> F{"검토 통과?"}
    F -->|예| G["검증된 결과 · 비용 기록"]
    D -->|아니오| H["실패 증거 · 원인 분류"]
    F -->|아니오| H
    H --> I{"재시도 예산 남음?"}
    I -->|아니오| X
    I -->|예| J["도구 교정 또는 모델 승격"]
    J --> C
    G --> K["실행 로그 · 회귀평가"]
```

*원문에서 추출한 패턴을 조합한 제안 구조이며, 특정 우승팀의 전체 아키텍처를 재현한 것은 아니다.*

## 05 · 바로 적용할 기술 7가지

| # | 기술 | 구현 방법 / 검증 기준 | 참고 저장소 |
| ---: | --- | --- | --- |
| 1 | **결정론적 검증 게이트** | 실제 테스트·빌드·체커를 통과한 결과만 완료 처리. 실패 후보는 랭킹에서 제외 | [PatcherY](https://github.com/shellphish/PatcherY) · [RadeonFlow](https://github.com/RadeonFlow/RadeonFlow_Kernels) |
| 2 | **실패 친화적 도구 응답** | 타임아웃·종료코드·핵심 로그·편집 diff 반환. 중복 조회 횟수 측정 | [oppi](https://github.com/huggingface/oppi) |
| 3 | **Preflight + Turn-0 스냅샷** | 모델 호출 전에 환경·입력 점검. 정상일 때만 필요한 도구·경로 정보 주입 | [Meta-Harness Artifact](https://github.com/stanford-iris-lab/meta-harness-tbench2-artifact) |
| 4 | **독립 반박 리뷰** | 작성자와 승인자 권한 분리. 중요한 변경의 반려 근거 기록 | [codex-plugin-cc](https://github.com/openai/codex-plugin-cc) |
| 5 | **증거 중심 인계** | 전체 대화 대신 현재 산출물·실패 테스트·기대/실제값·기각 전략 전달 | [arc-code](https://github.com/jerber/arc-code) · [Poetiq](https://github.com/poetiq-ai/poetiq-arc-agi-solver) |
| 6 | **동적 모델 라우팅** | 반복 실패 시 상위 모델 승격, 단순 구간 복귀 시 비용 절감. 재시도 상한 설정 | [Switchyard](https://github.com/NVIDIA-NeMo/Switchyard) |
| 7 | **로그 기반 하네스 진화** | 프롬프트·도구·미들웨어·스킬·서브에이전트·메모리 등을 Git으로 추적하고 회귀평가 | [AHE](https://github.com/china-qijizhifeng/agentic-harness-engineering) · [Meta-Harness](https://github.com/stanford-iris-lab/meta-harness) |

## 06 · 성능보다 먼저 확인할 것

| **0–8%p** | **최대 40–41배** | **최소 2×2** |
| :---: | :---: | :---: |
| 동일 모델의 하네스 교체 시 보고된 정확도 격차 | 성공 1건당 토큰 소비 격차 | 권장 모델 × 하네스 교차평가 |

하네스 변경이 정답률을 높이더라도 비용이 더 크게 증가하거나 다른 모델에서 성능이 떨어질 수 있다. 따라서 **성공률 · 성공당 비용 · 실행 시간 · 회귀 실패**를 함께 측정해야 한다.

**실무 적용 순서 (제안)**

1. **기준선:** 기존 하네스에서 동일 과제의 성공률·토큰·시간을 기록한다.
2. **신뢰성:** Preflight, 테스트 게이트, 도구 응답부터 교정한다.
3. **효율:** 실패 증거 인계와 모델 승격을 추가하고 성공당 비용을 비교한다.
4. **일반화:** 다른 모델과 미사용 평가셋에서 회귀 여부를 확인한 후 채택한다.

---

**조사 범위와 한계** — 28개 계정·91개 저장소의 존재 확인은 원조사 기록 기준이며, 35개 프로젝트의 심층 검토는 주로 README·메타데이터에 기반한다. 개별 소스 전체 감사, 비공개 우승팀 설정 및 최신 상용 하네스 내부 구현은 확인 범위 밖이다. 위 설계 제안은 개별 환경에서 별도 검증이 필요하다.

[전체 조사 보고서](report.md) · [91개 GitHub 저장소](github-inventory.md) · [상세 기술 해설](docs/guide.md)
