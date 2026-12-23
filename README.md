<h1 align="center">MV Labeling</h1>

<p align="center">
  <b>클릭 한 번으로 윤곽을 따는 AI 라벨링, 손으로 빠르게 그리는 수동 라벨링.</b><br>
  박스 · 폴리곤 · 회전 박스(OBB)를 그려 학습용 데이터를 만드는 데스크톱 프로그램입니다.
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/yyminseok/MV-Labeling-releases?label=%EC%B5%9C%EC%8B%A0%20%EB%B2%84%EC%A0%84&color=4c8bf5" alt="최신 버전"></a>
  <a href="../../releases"><img src="https://img.shields.io/github/downloads/yyminseok/MV-Labeling-releases/total?label=%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C&color=2ea44f" alt="다운로드"></a>
  <img src="https://img.shields.io/badge/Windows%2010%2B-0078D6?logo=windows&logoColor=white" alt="Windows">
  <img src="https://img.shields.io/badge/Linux%20x64-FCC624?logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/SAM2-AI%20%EB%9D%BC%EB%B2%A8%EB%A7%81-8a63d2" alt="SAM2">
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ 내려받기</b></a> ·
  <a href="manual/MV_Labeling.md"><b>📖 수동판 매뉴얼</b></a> ·
  <a href="manual/MV_Auto_Labeling.md"><b>📖 AI판 매뉴얼</b></a>
</p>

<p align="center"><img src="promo/hero_dark.png" width="100%" alt="MV Labeling 메인 화면: 공구 사진에 박스·폴리곤·회전 박스 라벨"></p>

---

## ✨ 특징

| 기능 | 설명 |
|---|---|
| 🤖 **SAM2 자동 윤곽** | 물체를 클릭하면 AI가 윤곽을 잡아 줍니다. 넘친 곳은 우클릭으로 다듬습니다. GPU가 없어도 CPU로 동작합니다. |
| ✏️ **세 가지 라벨 유형** | Seg(폴리곤) · BBox(사각형) · OBB(회전 박스). 꼭짓점 추가·삭제, 회전, 크기 조절까지 그 자리에서. |
| 💾 **익숙한 저장 형식** | LabelMe JSON · YOLO TXT · Pascal VOC XML, 폴더 전체를 MS COCO JSON으로 내보내기. 저장 중 꺼져도 파일이 깨지지 않습니다. |
| ⌨️ **키보드 중심 작업** | `A`/`D`로 이미지 넘기기, 고정 라벨로 이름 묻지 않기, 단축키·마우스 버튼 직접 지정. |
| 🗂️ **많은 이미지도 가볍게** | 하위 폴더 포함, 완료/미완료·클래스 필터, 파일명 검색, 클래스별 숨기기. |
| 🔄 **알아서 업데이트** | 새 버전이 나오면 버튼 하나로 업데이트. 설정·단축키·라벨은 그대로. |

## 🎬 이렇게 씁니다

### 클릭 한 번으로 윤곽 (AI판)

<p align="center"><img src="promo/sam_click.gif" width="900" alt="SAM 클릭으로 공구 윤곽 따기"></p>

좌클릭은 포함, 우클릭은 제외. `Enter`로 확정하면 지금 고른 유형(Seg·BBox·OBB)으로 들어갑니다.

### 박스 그리고 이름 붙이기

<p align="center"><img src="promo/draw_box.gif" width="900" alt="박스 그리기 후 클래스 입력"></p>

### 폴리곤과 회전 박스

<p align="center"><img src="promo/draw_poly_obb.gif" width="900" alt="폴리곤 그리기와 회전 박스 편집"></p>

### 검사 이미지에도

<p align="center"><img src="promo/pcb_dark.png" width="900" alt="PCB 기판 콘덴서·부품 라벨링"></p>

### 라이트 테마

<p align="center"><img src="promo/hero_light.png" width="900" alt="라이트 테마"></p>

### 단축키는 유형별로, 원하는 대로

<p align="center"><img src="promo/settings.png" width="640" alt="설정창 단축키 페이지"></p>

---

## 두 가지 판

| 판 | 이런 분께 |
|---|---|
| **MV Labeling** | 직접 그려서 라벨링. 가볍고 빠름, 모델 필요 없음 |
| **MV Auto Labeling** | 물체를 클릭하면 AI(SAM2)가 윤곽을 찾아 줌 + 직접 그리기도 전부 가능 |

처음이라면 **MV Labeling**부터 써 보세요. 둘 다 설치해도 서로 영향이 없습니다.

## 📦 설치

### Windows

1. [최신 릴리스](../../releases/latest)에서 설치 파일을 받습니다.
   - 수동판: `MV_Labeling_Setup-<버전>.exe`
   - AI판: `MV_Auto_Labeling_Setup-<버전>.exe`
2. 받은 파일을 실행합니다.
   - **"Windows의 PC 보호"** 창이 뜨면 **추가 정보 → 실행**을 누르세요. 코드 서명이 없는 프로그램이라 뜨는 창입니다.
3. 바로가기를 고르고 **설치 → 마침**. 바탕화면의 바로가기로 실행합니다.

- 관리자 권한이 필요 없고, 인터넷이 없어도 설치됩니다.
- AI판은 AI 모델을 **처음 쓸 때** 인터넷으로 받습니다(한 번만).
- 설치 없이 쓰려면 `MV_Labeling-<버전>.zip`을 풀고 `MV_Labeling.exe`를 실행해도 됩니다(이 경우 자동 업데이트는 안 됨).

### Linux (AI판, x64)

```bash
tar xzf MV_Auto_Labeling-<버전>-linux-x64.tar.gz && ./MV_Auto_Labeling/install.sh
```

- sudo가 필요 없습니다. 앱 메뉴와 바탕화면에 아이콘이 생깁니다.
- NVIDIA GPU가 있으면 SAM을 처음 쓸 때 GPU 가속 파일(약 1.2 GB)을 받을지 묻습니다.
- 제거: `~/.local/share/AutoLabeling/MV_Auto_Labeling/launcher/uninstall.sh`

## 🚀 기본 사용 순서

처음 켜면 사용법 안내 창이 뜹니다(나중에 **보기 → 사용법 안내**).

1. **폴더 열기** (`Ctrl+O`): 이미지가 있는 폴더를 고릅니다. 오른쪽에 이미지 목록이 나옵니다.
2. **라벨 유형 고르기**: 왼쪽 도구 막대에서 Seg / BBox / OBB.
3. **그리기**

   | 유형 | 그리는 법 |
   |---|---|
   | BBox | 끌어서 그림 |
   | Seg | 클릭으로 점을 찍고, 첫 점 다시 클릭·더블클릭·`Enter`로 완성 |
   | OBB | 한 변의 두 점을 클릭하고, 세 번째 클릭으로 폭 지정 |

   잘못 찍은 점은 우클릭 또는 `Backspace`, 그리던 것 전체 취소는 `Esc`.
4. **이름 입력**: 도형을 완성하면 커서 옆에 이름 창이 뜹니다. 같은 이름을 계속 쓸 때는 **고정 라벨**(`Ctrl+L`)을 켜 두면 묻지 않습니다.
5. **저장** (`Ctrl+S`) 후 **다음 이미지** (`D`). **설정 → 라벨링 → 자동 저장**을 켜면 넘길 때 저절로 저장됩니다.

**고치기(편집 모드, `E`)**: 클릭해 선택 → 끌어서 이동, 핸들로 크기 조절 · `Ctrl`+클릭 여러 개 선택 · `Ctrl`+끌기 복사 · `F2` 이름 바꾸기 · `Delete` 삭제 · `Ctrl+Z`/`Ctrl+Y`.

## 💾 저장 형식

**설정 → 라벨링 → 저장 포맷**에서 고릅니다. 라벨 파일은 기본적으로 이미지와 같은 폴더에 저장됩니다(**파일 → 라벨 저장 폴더**로 바꿀 수 있음).

| 형식 | 파일 | 비고 |
|---|---|---|
| LabelMe JSON | `이미지이름.json` | 기본값 |
| YOLO TXT | `이미지이름.txt` + `classes.txt` | OBB는 이 형식으로 저장 |
| Pascal VOC | `이미지이름.xml` | BBox만 |
| COCO JSON | 폴더 전체를 파일 하나로 | **파일 → COCO로 내보내기** |

## ⌨️ 자주 쓰는 단축키

| 키 | 동작 | 키 | 동작 |
|---|---|---|---|
| `Ctrl+O` | 폴더 열기 | `E` | 편집 모드 |
| `A` / `D` | 이전 / 다음 이미지 | `Ctrl+S` | 저장 |
| `Enter` | 라벨 확정 | `Esc` | 취소 |
| `Ctrl+Z` / `Ctrl+Y` | 되돌리기 / 다시 실행 | `Delete` | 라벨 삭제 |
| `Ctrl+C` / `Ctrl+V` | 복사 / 붙여넣기 | `V` | 라벨 모두 숨기기 |
| `P` (누르는 동안) | 원본 이미지 보기 | `Ctrl+F` | 화면 맞춤 |
| 휠 | 확대·축소 | 휠 누르고 끌기 | 화면 이동 |

전체 목록은 **보기 → 단축키 보기**. 키와 마우스 버튼(옆 버튼·휠 클릭 등)은 **설정 → 단축키**에서 유형별로 바꿀 수 있습니다.

<details>
<summary><b>🔄 업데이트 · 제거</b></summary>

- 새 버전이 나오면 프로그램 **오른쪽 위에 업데이트 버튼**이 나타납니다. 누르면 저장 여부를 확인한 뒤 새 버전으로 바뀌고 다시 켜집니다. 설정·단축키·라벨은 그대로입니다.
- 제거: **Windows 설정 → 앱**에서 MV Labeling을 제거합니다. 라벨 파일과 설정은 남습니다.

</details>

<details>
<summary><b>❓ 자주 묻는 것</b></summary>

- **단축키가 안 먹어요** → 입력칸(고정 라벨·검색)에 커서가 있으면 글자 입력이 우선입니다. `Esc`를 누르거나 이미지를 한 번 클릭하세요.
- **라벨이 안 보여요** → `V`(모두 숨기기)를 눌렀거나, 오른쪽 LABELS 목록의 체크가 꺼져 있는지 확인하세요.
- **OBB를 고르니 저장 형식이 YOLO로 바뀌었어요** → 정상입니다. OBB는 YOLO TXT로만 저장되고, 다른 유형으로 돌아가면 원래 형식으로 돌아갑니다.
- **특정 클래스가 있는 이미지만 보고 싶어요** → 이미지 목록 검색칸 옆 **깔때기**를 눌러 클래스를 고르세요. 상태(완료/미완료)와 함께 걸 수 있습니다. 오른쪽 LABELS의 **폴더 전체**에서 클래스를 더블클릭해도 됩니다.
- **AI판 SAM이 작은 물체를 잘 못 잡아요** → **설정 → SAM → 클릭 영역 확대**를 켜 보세요.
- **클래스 이름을 한꺼번에 바꾸고 싶어요** → **편집 → 클래스 이름 일괄 변경**. 폴더 전체 라벨이 바뀌고 **되돌릴 수 없으니**, 필요하면 먼저 라벨 폴더를 복사해 두세요.

</details>

---

<sub>
릴리스 구성: <code>v&lt;버전&gt;</code> = 프로그램(설치 파일·zip·Linux tar.gz), <code>models-v1</code> = AI판이 자동으로 받는 모델(직접 받을 필요 없음).<br>
화면 예시 사진: Wikimedia Commons — 공구 세트 by Wilfredo Rodríguez (CC0), 공구 by M338 (Public domain), 기판 by Giovanna 27 (<a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>). 자세한 출처는 <a href="promo/ATTRIBUTION.md">promo/ATTRIBUTION.md</a>.
</sub>
