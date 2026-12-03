# 🧠 memory — 메모리 반도체

> **메모리 = 데이터를 저장하는 반도체.** 계산하는 반도체(CPU·GPU = 로직)와 짝을 이룬다.
> 비유: CPU가 **요리사**라면 DRAM은 **조리대**(빠르지만 퇴근하면 치움), NAND는 **냉장고·창고**(느리지만 오래 보관).

![메모리 계층](images/memory-hierarchy.svg)

| # | 파일 | 내용 |
|---|---|---|
| 1 | [01-memory-basics.md](01-memory-basics.md) | 메모리 계층, DRAM vs NAND 원리, 3D NAND |
| 2 | [02-hbm-and-market.md](02-hbm-and-market.md) | HBM 구조, 왜 AI에 필요한가, 메모리 산업 특징 |

## 핵심 3줄
1. **DRAM**: 빠르고 전원 끄면 사라짐 → 메인 메모리
2. **NAND**: 느리지만 전원 꺼도 유지, 싸고 큼 → SSD
3. **HBM**: DRAM을 수직으로 쌓아 GPU 옆에 붙인 것 → AI 서버의 핵심 부품
