# MV Labeling

이미지 라벨링 프로그램 (Windows 10/11, 64비트).
사각형·회전 사각형·폴리곤 라벨을 그리고 LabelMe JSON·YOLO TXT·Pascal VOC 로 저장합니다 (COCO 내보내기).

| 판 | 설명 |
|---|---|
| **MV Labeling** | 수동 라벨링 전용 |
| **MV Auto Labeling** | 수동 + SAM2 자동 라벨링 (클릭하면 물체 윤곽을 찾아 줌) |

## 설치

[Releases](../../releases/latest) 에서 받습니다.

- **`MV_Labeling_Setup-<버전>.exe`** 또는 **`MV_Auto_Labeling_Setup-<버전>.exe`** 를 실행하면 설치됩니다 (권장).
  - 관리자 권한이 필요 없습니다. 바탕화면·시작 메뉴에 바로가기가 생깁니다.
  - 처음 실행할 때 "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행** 을 누르세요 (코드 서명이 없어서 뜹니다).
  - 인터넷이 없어도 설치됩니다. Auto 판의 SAM 모델은 처음 쓸 때 인터넷으로 받습니다.
- 설치 없이 쓰려면 `MV_Labeling-<버전>.zip` / `MV_Auto_Labeling-<버전>.zip` 을 풀고 exe 를 실행합니다 (자동 업데이트 없음).

## 업데이트

설치판은 새 버전이 나오면 프로그램 오른쪽 위에 **업데이트 버튼**이 나타납니다. 누르면 저장 확인 후 새 버전으로 바뀌고 다시 켜집니다.

## 제거

Windows 설정 → 앱 에서 제거합니다. 라벨 파일과 설정은 남습니다.

## 릴리스

- `v<버전>` : 프로그램 (설치 파일, zip)
- `models-v1` : Auto 판이 받는 SAM2 모델 (직접 받을 필요 없음)
