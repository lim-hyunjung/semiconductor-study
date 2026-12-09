# 🔬 semiconductor-study

반도체 산업·공정 공부 기록. **메모리 / 마스크 / 파운드리** 세 갈래로 정리합니다.

![반도체 밸류체인](images/value-chain.svg)

## 한눈에: 세 갈래는 무엇인가
| 갈래 | 한 줄 정의 | 비유 | 폴더 |
|---|---|---|---|
| 🧠 **메모리** | 데이터를 **저장**하는 반도체 (DRAM, NAND, HBM) | 책상(DRAM)과 책장(NAND) | [`memory`](memory) |
| 🎞️ **마스크** | 웨이퍼에 회로를 찍어내는 **원본 필름** (포토마스크) | 사진 인화용 필름 원판 | [`mask`](mask) |
| 🏭 **파운드리** | 남이 설계한 칩을 **대신 만들어주는** 제조 서비스 | 주문 생산 공장 | [`foundry`](foundry) |

> 세 가지는 따로가 아니라 **하나의 흐름**이다.
> 설계 데이터 → **마스크** 제작 → **파운드리/메모리 공장**에서 마스크로 웨이퍼에 회로를 찍음 → 칩 완성.
> 메모리 회사도 자기 공장(FAB)에서 마스크를 써서 만든다. 즉 **마스크는 모든 칩의 출발점**.

## 📚 커리큘럼
### 0단계: 기초 & 산업 구조 (먼저 보기)
| 폴더 | 노트 |
|---|---|
| 🧱 [`basics`](basics) | [01 반도체란?](basics/01-what-is-semiconductor.md) · [02 반도체 종류](basics/02-chip-types.md) · [03 **8대 공정 상세**](basics/03-8-processes-detail.md) |
| 🌐 [`industry`](industry) | [01 **팹리스·파운드리·IDM·OSAT…**](industry/01-players.md) · [02 나라별 지도](industry/02-global-map.md) · [03 지표·사이클](industry/03-metrics-cycle.md) |
| 📖 | [용어 사전](glossary.md) · [🎤 면접 대비 Q&A](interview-qa.md) |

### 1~3단계: 세 갈래 심화
| 단계 | 메모리 | 마스크 | 파운드리 |
|---|---|---|---|
| 1. 개념 | [01 메모리 기초](memory/01-memory-basics.md) | [01 포토마스크 기초](mask/01-photomask-basics.md) | [01 파운드리 기초](foundry/01-foundry-basics.md) |
| 2. 공정·구조 | [02 HBM·시장](memory/02-hbm-and-market.md) | [02 EUV 마스크](mask/02-euv-mask.md) | [02 8대 공정](foundry/02-8-processes.md) |
| 3. 심화 | | [03 결함 검사·수율](mask/03-defect-inspection-yield.md) | [03 공정 노드·패키징](foundry/03-node-packaging.md) |

## 규칙
- 매일 `daily/YYYY-MM-DD.md` 1개 (짧아도 OK)
- 공개 자료(뉴스·논문·공식 자료) 기준으로 쓰고 출처 남기기
- 회사 시스템·고객사·내부 데이터는 올리지 않기
- 그림은 이해를 돕기 위해 **단순화**한 것 (실제 치수·비율과 다름)
