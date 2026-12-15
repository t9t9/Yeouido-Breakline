# BREAKLINE · 여의도

**서울 여의도를 무대로 한 1인칭 3D 파괴 샌드박스**  
A first-person destruction sandbox set in a fictional reimagining of Yeouido, Seoul.

**[Windows x64 게임 다운로드 · Download the game (ZIP, 119 MB)](https://github.com/t9t9/BREAKLINE-Yeouido/releases/download/windows-2026-12-15/BREAKLINE-Godot-Windows.zip)**　·　[실행 안내 · Release notes](https://github.com/t9t9/BREAKLINE-Yeouido/releases/tag/windows-2026-12-15)

압축을 모두 풀고 `breakline.dll`과 같은 폴더에 있는 `BREAKLINE-Godot.exe`를 실행하세요. Vulkan 지원 그래픽 카드가 필요합니다.

Extract the entire ZIP and run `BREAKLINE-Godot.exe` with `breakline.dll` in the same folder. Requires Vulkan. The game interface is in Korean.

[![여의도역에서 고가철도까지 이어지는 16초 플레이 영상 · 16 seconds of gameplay](media/gameplay.gif)](media/00-BREAKLINE.mp4)

[16초 플레이 하이라이트 · Watch the 16-second gameplay highlights](media/00-BREAKLINE.mp4)　·　[한국어](#kr)　·　[English](#en)　·　[Gallery](#gallery)

<a id="kr"></a>
## 여의도역 3번 출구에서

빗물이 고인 횡단보도 너머로 붉은 기둥의 쇼핑몰이 보인다. 유리 외벽이 떨어지고 건물 한쪽이 기울기 시작한다. 먼지가 걷히자 건물 뒤로 지나가는 고가철도가 눈에 들어온다. 검은 차체에 금빛 글자가 새겨진 **AURUM** 화물칸을 도로로 떨어뜨리는 게 두 번째 목표다.

두 목표를 마쳐도 도시는 초기화되지 않는다. 방금 무너진 건물의 잔해 사이를 걸어 보거나, 비행 모드로 올라가 한강과 63빌딩을 배경으로 달라진 거리를 내려다볼 수 있다.

### 개발 기록

- **도시** — 여의도역과 국제금융로, 63빌딩, 한강공원과 붉은 아치교를 게임에 맞게 재구성했다. 보행자와 차량이 오가는 거리에는 한글 간판과 젖은 노면의 반사를 더했다.
- **붕괴** — Godot 4.8에서 C++ 게임 로직과 Rust의 Rapier 물리 시뮬레이션을 연결했다. 초당 60번 구조물의 지지 상태와 충돌을 계산한다. 떨어진 외벽과 바닥판은 도로에 쌓이고, 멈춘 잔해도 충격을 받으면 다시 움직인다.
- **불빛과 연기** — 8종의 장비 중 4종에 입체 연기와 유체 효과를 추가했다. 3차원 격자에서 미리 계산한 연기 밀도와 발광량을 보간해 불꽃이 사라진 뒤에도 연기가 말려 올라가도록 했다.
- **성능** — 건물, 차량, 보행자와 잔해의 세부 묘사를 거리에 따라 조절한다. 별도로 생성하는 물리 잔해는 최대 512개이며, 그래픽 품질은 세 단계다.

<a id="en"></a>
## Outside Yeouido Station

Across the rain-slick crossing at Exit 3 stands a shopping mall framed in red steel. Bring the mall down and watch the glass panels fall away. As the dust clears, an elevated railway comes into view. Find the black freight car with **AURUM** in gold on its side and bring it down to the street below.

The city stays as you left it when both objectives are complete. Walk through the rubble or switch to flight mode to see the changed streets against the Han River and the 63 Building.

### Development notes

- **City** — The game recreates the area around Yeouido Station, IFC Mall, the 63 Building and Hangang Park. Korean storefront signs, passing cars, pedestrians and reflections in the wet asphalt bring the streets to life.
- **Destruction** — Godot 4.8 connects C++ game logic to Rapier physics in Rust. The simulation checks structural support and collisions 60 times a second. Facade panels and floor slabs pile up in the road. Another impact can set settled debris in motion again.
- **Light and smoke** — Four of the eight equipment slots now use volumetric smoke. The renderer interpolates density and glow from a precomputed 3D fluid simulation, so the plume keeps curling upward after the flames recede.
- **Performance** — Buildings, cars, pedestrians and rubble change detail with distance. The game limits extra physics fragments to 512 and offers three graphics presets.

<a id="gallery"></a>
## 플레이 화면 · Gallery

게임에서 직접 캡처한 1920 × 1080 화면입니다. 이미지를 누르면 원본이 열립니다.  
Select any in-game screenshot to open it at full resolution.

| 여의도역 3번 출구 · Exit 3 | 63빌딩과 IFC · Skyline |
|:---:|:---:|
| [![여의도역 3번 출구 · Exit 3](media/01-street.png)](media/01-street.png) | [![63빌딩과 IFC · Skyline](media/02-gold.png)](media/02-gold.png) |

| 화염과 연기 · Fire and smoke | 쇼핑몰 붕괴 · Mall collapse |
|:---:|:---:|
| [![화염과 연기 · Fire and smoke](media/03-fluid-6.png)](media/03-fluid-6.png) | [![쇼핑몰 붕괴 · Mall collapse](media/04-collapse.png)](media/04-collapse.png) |

| AURUM 화물칸 · Freight car | 무너진 뒤 · Aftermath |
|:---:|:---:|
| [![AURUM 화물칸 · Freight car](media/05-rail.png)](media/05-rail.png) | [![무너진 뒤 · Aftermath](media/06-rubble.png)](media/06-rubble.png) |

| 한강공원 · Hangang Park | 교차로의 불빛 · Light trails |
|:---:|:---:|
| [![한강공원 · Hangang Park](media/07-river.png)](media/07-river.png) | [![교차로의 불빛 · Light trails](media/08-salvo-trails.png)](media/08-salvo-trails.png) |

### 07 · 미사일 폭격 유도장치 · Missile strike controller

| 5초 카운트다운 · Five-second countdown | 연속 폭발 6/10 · Sixth impact of ten |
|:---:|:---:|
| [![단말기와 화면에 표시된 5초 카운트다운 · Countdown on the controller and HUD](media/13-salvo-countdown.png)](media/13-salvo-countdown.png) | [![여섯 번째 폭발과 연기 궤적 · Smoke trails and falling panels at the sixth impact](media/14-salvo-impact.png)](media/14-salvo-impact.png) |

### 도시의 다른 풍경 · More views of the city

| 국제금융로 · IFC Mall | 횡단보도 · Street life |
|:---:|:---:|
| [![국제금융로 · IFC Mall](media/09-ifc.png)](media/09-ifc.png) | [![횡단보도 · Street life](media/10-people.png)](media/10-people.png) |

| 붉은 아치교 · The red arches | 도시 위의 구름 · Cloud over the city |
|:---:|:---:|
| [![붉은 아치교 · The red arches](media/11-bridge.png)](media/11-bridge.png) | [![도시 위의 구름 · Cloud over the city](media/12-star-cloud.png)](media/12-star-cloud.png) |

---

**Windows x64 · Vulkan · Godot 4.8 · C++ · Rust**

이 저장소에는 게임 소개와 직접 녹화한 플레이 영상, 스크린샷을 공개합니다.  
This repository contains the project overview, gameplay recording and screenshots.

