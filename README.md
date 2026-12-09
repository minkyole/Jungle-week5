<div align="center">

# ⚡ Week 05 · BVH · HZB 컬링 최적화

**대량 오브젝트를 위한 렌더링 최적화**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![DirectX 11](https://img.shields.io/badge/DirectX_11-107C10?style=for-the-badge&logo=xbox&logoColor=white)
![HLSL](https://img.shields.io/badge/HLSL-5E5E5E?style=for-the-badge)
![ImGui](https://img.shields.io/badge/ImGui-1E1E1E?style=for-the-badge)
![Tracy](https://img.shields.io/badge/Tracy_Profiler-E34F26?style=for-the-badge)

*크래프톤 정글 게임테크랩 4기 · 5주차 · 팀 프로젝트*

</div>

---

## 📖 소개

오브젝트가 많은 씬에서 프레임을 끌어올리는 최적화 주차였습니다. 저는 **BVH 컬링 · 피킹, HZB 오클루전 컬링, 캐시 최적화, 프로파일링**을 맡았습니다.

## 🙋 내가 맡은 부분

| | 기⁠능 | 내⁠용 |
|:---:|---|---|
| 🌳 | **컬⁠링** | BVH 기⁠반 절⁠두⁠체 컬⁠링 · 피⁠킹, 평⁠면 마⁠스⁠크 컬⁠링, HZB 오⁠클⁠루⁠전 컬⁠링 |
| 💾 | **캐⁠시 최⁠적⁠화** | World Matrix · AABB · 텍⁠스⁠처 · 샘⁠플⁠러 캐⁠시, 움⁠직⁠였⁠을 때⁠만 Refit |
| 📊 | **프⁠로⁠파⁠일⁠링** | `ScopeCycleCounter`, Tracy 구⁠간 · 플⁠롯, Stat 표⁠시 |

> 📂 **주요 파일:** `FBVH.*`, `FFrustum.h`, `UStaticMeshComponent.cpp`, `Renderer.cpp`

## 🔁 동작 흐름

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart TD
    A[프레임 시작] --> B[움직인 물체만<br/>BVH Refit]
    B --> C[BVH 절두체<br/>순회<br/>평면 마스크]
    C --> D[HZB 오클루전<br/>테스트]
    D --> E[보이는 메시만<br/>수집]
    E --> F[캐시된 상태로<br/>Draw]
```

## 🚀 빌드 및 실행

`week5_team4-main/premake5.lua`로 솔루션을 생성한 뒤 Visual Studio 2022로 빌드합니다. (Windows · x64)

## 👥 팀

| 팀⁠원 | 내 커⁠밋 |
|---|:---:|
| ppika-chu, minkyole, VirtualExplorer7613, dev-ghlee | 26개 (merge 제⁠외) |

> 🏷️ 최종 제출본: [v1.0](https://github.com/minkyole/Jungle-week5/releases/tag/v1.0)

---

<div align="center">

[📚 전체 주차 보기 · Jungle-TechLab](https://github.com/minkyole/Jungle-TechLab)

</div>
