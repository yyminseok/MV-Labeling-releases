# MV Auto Labeling 사용자 매뉴얼

> **범위**: AI판 <b>MV Auto Labeling</b> 기준입니다. 1~9장은 수동판과 같고(툴바·설정에 SAM이 더 있음), SAM 사용법은 [10장](#10-sam-자동-라벨링-ai판)에 있습니다. 수동판은 [MV_Labeling.md](MV_Labeling.md).

<p align="center"><img src="img/ai_main_dark.png" width="640" alt="MV Auto Labeling 화면 (다크 테마)"></p><p align="center"><sub>MV Auto Labeling 화면 (다크 테마)</sub></p>

스크린샷은 합성 예시 이미지입니다. 이 파일은 `tools/make_manual.py` 가 만듭니다(직접 고치면 다음 실행 때 덮어써지니 그 스크립트를 고치세요).

## 목차

1. [시작하기와 화면 구성](#1-시작하기와-화면-구성)
2. [이미지 폴더 열기와 저장](#2-이미지-폴더-열기와-저장)
3. [라벨 그리기](#3-라벨-그리기)
4. [편집 모드](#4-편집-모드)
5. [보기 기능](#5-보기-기능)
6. [이미지 목록](#6-이미지-목록)
7. [COCO로 내보내기](#7-coco로-내보내기)
8. [설정창과 단축키 보기](#8-설정창과-단축키-보기)
9. [단축키 전체 표와 자주 묻는 문제](#9-단축키-전체-표와-자주-묻는-문제)
10. [SAM 자동 라벨링 (AI판)](#10-sam-자동-라벨링-ai판)

## 1. 시작하기와 화면 구성

<p>이 프로그램은 이미지에 박스·폴리곤·회전 박스(OBB) 라벨을 직접 그려 저장하는 도구입니다. AI판 <b>MV Auto Labeling</b>(MV_Auto_Labeling.exe)은 직접 그리기에 더해, 물체를 몇 번 클릭하면 SAM(AI)이 모양을 찾아 라벨로 만들어 줍니다(10장). SAM 모델은 따로 내려받으며, 모델이 없어도 직접 그리기는 그대로 쓸 수 있습니다. 개발 환경에서는 <kbd>.venv\Scripts\python.exe main.py</kbd> 로 실행합니다.</p>

<p><b>설치·업데이트</b>: 릴리스 페이지의 installer zip을 풀고 install.cmd 를 실행하면 바탕화면·시작 메뉴에 바로가기가 생깁니다. 지금 버전은 제목 표시줄 오른쪽(─ □ ✕ 왼쪽)에 회색으로 보입니다. 새 버전이 나오면 그 자리가 초록 <b>↑ v새 버전</b> 버튼으로 바뀝니다(켤 때와 켜 둔 동안 4시간마다 확인, 마우스를 올리면 바뀐 내용). 누르고 [업데이트]를 고르면 저장 확인 뒤 프로그램이 닫히고, 작은 진행 창에 받는 중 % → 설치 중 → 다시 시작이 보인 뒤 새 버전이 열립니다. 실패하면 이유를 보여 주고 기존 버전이 열립니다. install.cmd 로 설치하지 않았으면(zip 을 풀어 바로 실행) 릴리스 페이지가 열립니다.</p>

<p align="center"><img src="img/ai_main_dark_num.png" width="640" alt="그림 1-1. 전체 화면 (다크 테마, 기본값). 번호는 아래 표의 ①~⑤"></p><p align="center"><sub>그림 1-1. 전체 화면 (다크 테마, 기본값). 번호는 아래 표의 ①~⑤</sub></p>

<table><tr><th>영역</th><th>내용</th></tr><tr><td>① 제목 표시줄</td><td>프로그램 아이콘, 메뉴(파일·편집·도구·보기), 버전(새 버전이 있으면 초록 업데이트 버튼), 최소화·최대화·닫기. 끌어서 이동, 더블클릭으로 최대화, 화면 가장자리에 붙이기는 일반 창과 같습니다. 전체화면에서는 숨겨집니다.</td></tr><tr><td>② 왼쪽 툴바</td><td>자주 쓰는 명령 아이콘. 마우스를 올리면 이름과 단축키가 보입니다(아래 표). 맨 아래 톱니바퀴 = 설정.</td></tr><tr><td>③ 이미지 뷰어</td><td>이미지와 라벨을 표시하고 그리는 곳. 마우스가 이미지 위에 있으면 왼쪽 아래에 픽셀 좌표(X, Y)가 보입니다.</td></tr><tr><td>④ 오른쪽 패널</td><td>FIXED LABEL(고정 라벨) · ANNOTATIONS(현재 이미지의 라벨 목록) · LABELS(클래스별 개수·표시) · PREPROCESS(설정에서 켰을 때) · IMAGES(이미지 목록). 뷰어와의 경계선을 끌어 폭을 바꿀 수 있습니다.</td></tr><tr><td>⑤ 상태바</td><td>도구(SAM / Manual, 편집 모드면 '· 편집 모드') · 라벨 유형 · 저장 포맷 · 자동 맞춤 ON/OFF · 이미지 크기와 확대 배율.</td></tr></table>

<p align="center"><img src="img/ai_menus.png" width="640" alt="그림 1-2. 제목 표시줄의 메뉴 (메뉴 오른쪽에 현재 단축키가 표시됨)"></p><p align="center"><sub>그림 1-2. 제목 표시줄의 메뉴 (메뉴 오른쪽에 현재 단축키가 표시됨)</sub></p>

### 왼쪽 툴바

<table><tr><th>아이콘</th><th>명령</th><th>기본 단축키</th></tr><tr><td><img src="img/icon_open.png" width="16"></td><td>폴더 열기</td><td><kbd>Ctrl+O</kbd></td></tr><tr><td><img src="img/icon_label_dir.png" width="16"></td><td>라벨 저장 폴더</td><td></td></tr><tr><td><img src="img/icon_save.png" width="16"></td><td>저장</td><td><kbd>Ctrl+S</kbd></td></tr><tr><td><img src="img/icon_prev.png" width="16"></td><td>이전 이미지</td><td><kbd>A</kbd></td></tr><tr><td><img src="img/icon_next.png" width="16"></td><td>다음 이미지</td><td><kbd>D</kbd></td></tr><tr><td><img src="img/icon_edit.png" width="16"></td><td>편집 모드</td><td><kbd>E</kbd></td></tr><tr><td><img src="img/icon_sam.png" width="16"></td><td>SAM 자동 라벨링</td><td></td></tr><tr><td><img src="img/icon_manual.png" width="16"></td><td>수동 그리기</td><td></td></tr><tr><td><img src="img/icon_mode_seg.png" width="16"></td><td>폴리곤 (Segmentation)</td><td></td></tr><tr><td><img src="img/icon_mode_bbox.png" width="16"></td><td>사각형 (Bounding Box)</td><td></td></tr><tr><td><img src="img/icon_mode_obb.png" width="16"></td><td>회전 박스 (OBB)</td><td></td></tr><tr><td><img src="img/icon_confirm.png" width="16"></td><td>라벨 확정</td><td><kbd>Return / Enter</kbd></td></tr><tr><td><img src="img/icon_undo.png" width="16"></td><td>되돌리기</td><td><kbd>Ctrl+Z / Backspace</kbd></td></tr><tr><td><img src="img/icon_reset.png" width="16"></td><td>취소</td><td><kbd>Esc</kbd></td></tr><tr><td><img src="img/icon_delete.png" width="16"></td><td>라벨 삭제</td><td><kbd>Delete</kbd></td></tr><tr><td><img src="img/icon_fit.png" width="16"></td><td>화면 맞춤</td><td><kbd>Ctrl+F</kbd></td></tr><tr><td><img src="img/icon_settings.png" width="16"></td><td>설정</td><td></td></tr></table>

<p>SAM과 펜(수동 그리기) 버튼 중 하나가 켜져 있어 어느 도구로 그릴지 보여 줍니다. 편집 모드 버튼은 따로 켜고 끄며, 켜져 있으면 선택·수정입니다.</p>

<p align="center"><img src="img/statusbar.png" width="520" alt="그림 1-3. 상태바"></p><p align="center"><sub>그림 1-3. 상태바</sub></p>

## 2. 이미지 폴더 열기와 저장

### 이미지 폴더 열기

<ul><li>파일 &gt; 폴더 열기(<kbd>Ctrl+O</kbd>) 또는 툴바 첫 아이콘으로 폴더를 고릅니다. 고른 폴더 바로 안의 png · jpg · jpeg · bmp · tif · tiff 파일이 목록에 들어갑니다.</li><li>하위 폴더의 이미지도 넣으려면 설정 &gt; 라벨링 &gt; 폴더에서 <b>폴더 열 때 하위 폴더 이미지 포함</b>을 켭니다. 목록에는 sub1/a.png 처럼 상대 경로로 보이고, 점(.)으로 시작하는 폴더·숨김 폴더·예전 백업 폴더(_rename_backup_…)·이미지 폴더 안의 라벨 저장 폴더는 읽지 않습니다. 설정을 바꾸면 열린 폴더를 다시 읽습니다.</li><li>정렬은 탐색기처럼 숫자를 숫자로 비교합니다(img2 다음 img10).</li><li>a.png와 a.jpg처럼 이름이 같고 확장자만 다른 이미지는 같은 라벨 파일을 쓰게 되므로, 폴더를 열 때 경고하고 그 이미지들은 라벨을 읽거나 저장하지 않습니다(서로 덮어쓰지 않게). 파일 이름을 다르게 바꾸세요. 단, a.png와 a.tif처럼 다른 형식이 있으면 tif만 목록에서 빼고 상태바에 알립니다.</li><li>tif · tiff: 여러 장이 든 파일은 첫 장만 열리고, 32비트 실수는 열리지 않으며, 16비트에 12비트 값이면 거의 검게 보입니다.</li><li>폴더를 열면 첫 이미지가 바로 열립니다(미완료 등 필터가 걸려 있으면 보이는 첫 이미지). 그다음부터는 <kbd>A</kbd> / <kbd>D</kbd> 로 이전·다음 이미지로 이동합니다(마지막 다음은 처음으로 돌아감 — 설정 &gt; 라벨링 &gt; 동작에서 끄면 처음·마지막에서 멈춤). 검색·필터를 쓰면 통과한 이미지로만 이동합니다(6장).</li></ul>

### 라벨 저장 폴더 (선택)

<ul><li>지정하지 않으면 라벨 파일은 <b>이미지와 같은 폴더</b>에 이미지 이름 + 확장자(.json / .txt / .xml)로 저장됩니다.</li><li>다른 폴더에 저장하려면 파일 &gt; 라벨 저장 폴더... 에서 고릅니다. 툴바 아이콘에 마우스를 올리면 현재 폴더가 보입니다.</li><li>다시 열어 취소를 누르면 '이미지와 같은 폴더에 저장하도록 되돌릴까요?'를 묻습니다.</li><li>폴더를 바꾸면 완료 표시와 지금 보고 있는 이미지의 라벨을 새 폴더 기준으로 다시 읽습니다.</li><li>하위 폴더 포함을 켜고 라벨 저장 폴더를 지정하면 하위 폴더 이미지의 라벨도 그 라벨 폴더 안에 저장됩니다. 설정 &gt; 라벨링 &gt; 폴더에서 방식을 고릅니다. <b>폴더 구조 따라</b>(기본): 라벨폴더/sub1/a.json, 라벨폴더/sub2/a.json — 이름이 같아도 겹치지 않습니다. <b>한 폴더에 모아서</b>: 라벨폴더/a.json — 이름이 같은 이미지가 둘 이상이면 폴더를 열 때 경고하고, 그 이미지들은 라벨을 읽지도 저장하지도 않습니다(서로 덮어쓰지 않게). 목록에 경고 색으로 보입니다.</li><li>YOLO의 classes.txt는 txt가 있는 폴더에서 라벨 폴더까지 올라가며 가장 가까운 것을 씁니다. 없으면 라벨 폴더에 하나 만듭니다(새 하위 폴더는 같은 classes.txt를 써서 클래스 번호가 같음). 내용이 다른 classes.txt가 여러 개면 폴더를 열 때 알려 줍니다.</li><li>방식을 바꿔도 이미 저장된 라벨 파일은 옮기지 않습니다. 바뀐 위치 기준으로 다시 읽습니다.</li></ul>

### 저장 포맷

<p>설정(툴바 맨 아래 톱니바퀴 또는 파일 &gt; 설정...) &gt; 라벨링 탭에서 고릅니다. 상태바에 현재 포맷이 보입니다.</p>

<table><tr><th>포맷</th><th>저장 가능한 도형</th><th>참고</th></tr><tr><td>LabelMe JSON (기본)</td><td>박스 · 폴리곤 · OBB</td><td>다른 도구가 넣은 추가 필드는 그대로 보존합니다.</td></tr><tr><td>YOLO TXT</td><td>박스 · 폴리곤 · OBB</td><td>좌표는 0~1로 정규화. 클래스 번호는 classes.txt 순서입니다. <b>OBB 모드는 항상 YOLO TXT로 저장</b>되며, 다른 모드로 돌아가면 원래 포맷으로 돌아갑니다.</td></tr><tr><td>Pascal VOC (XML)</td><td>박스만</td><td>VOC를 고르면 Bounding Box 모드만 쓸 수 있습니다. 이미 있던 폴리곤·OBB는 외접 사각형으로 저장된다고 알려 줍니다.</td></tr></table>

<p>이미지를 열 때는 현재 포맷의 라벨 파일을 먼저 읽고, 없으면 다른 포맷 파일을 읽습니다.</p>

### 저장과 자동 저장

<ul><li>파일 &gt; 저장(<kbd>Ctrl+S</kbd>): 현재 이미지의 라벨을 저장하고 저장 위치를 알려 줍니다. 목록의 점이 초록(완료)으로 바뀝니다.</li><li>라벨을 모두 지운 뒤 저장하면 기존 라벨 파일을 삭제할지 묻습니다.</li><li>저장하지 않은 채 이미지를 옮기거나 폴더를 열거나 창을 닫으면 '저장 / 저장 안 함 / 취소'를 묻습니다.</li><li>설정 &gt; 라벨링 &gt; <b>이미지 이동 시 자동 저장</b>을 켜면 묻지 않고 저장합니다(저장에 실패하면 그때는 묻습니다).</li></ul>

### classes.txt (클래스 목록)

<ul><li>라벨 저장 폴더(지정하지 않았으면 이미지 폴더)에 한 줄에 하나씩 클래스 이름을 적은 <b>classes.txt</b>를 두면 라벨 이름 입력창 목록에 나옵니다. 작업자마다 이름이 달라지는 것을 막을 수 있습니다.</li><li>YOLO TXT로 저장하면 classes.txt의 기존 순서(클래스 번호)는 그대로 두고, 새 이름만 뒤에 추가합니다. 번호를 고정하고 싶으면 작업 전에 classes.txt를 만들어 두세요.</li></ul>

### 클래스 이름 일괄 변경

<ul><li>편집 &gt; 클래스 이름 일괄 변경... 은 지금 연 폴더의 이미지 <b>전체</b>의 라벨 파일(json · txt · xml, 한 이미지에 여러 개면 모두)과 그 라벨 폴더의 classes.txt에서 클래스 이름을 한 번에 바꿉니다. 저장하지 않은 변경이 있으면 먼저 저장 여부를 묻습니다.</li><li><b>바꿀 이름</b>은 라벨 파일과 classes.txt에서 모은 목록에서 고르고, <b>새 이름</b>은 직접 입력합니다(기존 이름 자동완성). 두 이름이 같거나 비어 있으면 실행하지 않습니다. classes.txt가 없는 YOLO 라벨은 이름이 번호뿐이라 목록에 나오지 않습니다(먼저 classes.txt를 만드세요).</li><li>실행 전에 바뀌는 파일 수와 라벨 수를 보여 주고 확인을 받습니다. <b>되돌리기(Undo)는 되지 않고 백업도 만들지 않습니다</b>(원본이 남지 않음). 현재 이미지의 되돌리기 이력도 지워집니다. 결과 창에 바뀐 수와 실패한 파일이 나옵니다.</li><li>LabelMe는 라벨 이름만, Pascal VOC는 &lt;name&gt;만 바뀌고 나머지 내용은 그대로입니다.</li><li>YOLO TXT: 새 이름이 classes.txt에 없으면 classes.txt의 그 줄 이름만 바뀝니다(txt 파일은 그대로). 새 이름이 이미 있으면 두 클래스를 <b>합칩니다</b>: txt의 옛 번호를 새 번호로 바꾸고, 다른 클래스 번호가 밀리지 않도록 classes.txt의 옛 이름 줄은 지우지 않고 남겨 둡니다(이제 안 쓰는 이름).</li><li>라벨 저장 폴더를 다른 이미지 폴더와 같이 쓰면 classes.txt도 같이 쓰므로, 이름 변경은 목록에 없는 txt에도 새 이름으로 보이고 합치기는 목록 밖 txt를 옛 이름 그대로 둡니다. 이런 txt가 있으면 확인 창에 경고가 나옵니다.</li><li>옛 이름에 클래스 색이나 숨김을 지정해 두었다면 새 이름으로 옮길지 묻습니다. 끝나면 지금 보고 있는 이미지를 다시 읽고, 복사해 둔 라벨의 이름도 바꿉니다.</li></ul>

<p align="center"><img src="img/rename_class.png" width="280" alt="그림 2-1. 클래스 이름 일괄 변경 (scratch → defect)"></p><p align="center"><sub>그림 2-1. 클래스 이름 일괄 변경 (scratch → defect)</sub></p>

<p align="center"><img src="img/rename_class_confirm.png" width="340" alt="그림 2-2. 실행 전 확인 창 (예시 폴더: 라벨 파일 3개 + classes.txt)"></p><p align="center"><sub>그림 2-2. 실행 전 확인 창 (예시 폴더: 라벨 파일 3개 + classes.txt)</sub></p>

## 3. 라벨 그리기

<p>펜(수동 그리기) 버튼이 켜진 상태에서 그립니다. 라벨 유형은 툴바의 폴리곤 / 사각형 / 회전 박스 버튼, 도구 메뉴, 또는 설정창에서 바꿉니다. 그리는 중인 도형은 <b>주황색</b>(설정 &gt; 표시에서 변경)으로, 확정된 라벨은 클래스 색으로 그려집니다. SAM으로 클릭해서 만드는 방법은 10장을 보세요.</p>

### 박스 (Bounding Box)

<p>왼쪽 버튼으로 끌었다가 놓으면 완성되고 바로 라벨 이름 입력창이 뜹니다. 끌지 않은 단순 클릭은 무시합니다.</p>

<p align="center"><img src="img/draw_box.png" width="420" alt="그림 3-1. 박스를 끄는 중"></p><p align="center"><sub>그림 3-1. 박스를 끄는 중</sub></p>

### 폴리곤 (Segmentation)

<p>클릭할 때마다 꼭짓점이 추가됩니다. 3점 이상에서 <b>첫 꼭짓점(노란 점) 근처 클릭</b>, 더블클릭, 또는 <kbd>Return</kbd> / <kbd>Enter</kbd> 로 닫습니다.</p>

<p align="center"><img src="img/draw_polygon.png" width="460" alt="그림 3-2. 폴리곤을 찍는 중 (노란 점 = 첫 꼭짓점, 여기를 누르면 닫힘)"></p><p align="center"><sub>그림 3-2. 폴리곤을 찍는 중 (노란 점 = 첫 꼭짓점, 여기를 누르면 닫힘)</sub></p>

### 회전 박스 (OBB)

<p>한 변의 양 끝점을 차례로 클릭한 뒤, 세 번째 클릭으로 폭을 정하면 완성됩니다. 처음 클릭한 꼭짓점이 0번(앵커)입니다. OBB 모드로 바꿀 때 저장 포맷이 YOLO TXT가 아니면 YOLO TXT로 바꾼다는 안내가 뜹니다.</p>

<p align="center"><img src="img/draw_obb.png" width="460" alt="그림 3-3. OBB: 두 점을 찍고 세 번째 점 위치로 폭을 정하는 중"></p><p align="center"><sub>그림 3-3. OBB: 두 점을 찍고 세 번째 점 위치로 폭을 정하는 중</sub></p>

### 그리다가 고치기 · 취소

<table><tr><th>조작</th><th>동작</th></tr><tr><td>우클릭 · <kbd>Ctrl+Z</kbd> / <kbd>Backspace</kbd> · 마우스 뒤로 버튼(기본값)</td><td>마지막 점 취소</td></tr><tr><td><kbd>Esc</kbd></td><td>그리던 도형 전체 취소</td></tr><tr><td>이미지 밖</td><td>점은 이미지 범위 안으로 맞춰집니다.</td></tr></table>

### 라벨 이름 입력창

<ul><li>도형을 완성하면 마우스 커서 옆에 뜹니다.</li><li>목록 = 이번 실행에서 쓴 이름(열어 본 이미지의 라벨 파일에 있던 이름 포함) + classes.txt. 글자를 입력하면 그 글자가 들어간 이름만 남습니다(대소문자 무시).</li><li><kbd>↑</kbd> / <kbd>↓</kbd> 로 고르고 <kbd>Enter</kbd> 로 확정, 목록 더블클릭도 확정. 고른 항목이 없으면 입력한 글자가 이름이 됩니다.</li><li><kbd>Esc</kbd>(취소)를 누르면 그리던 도형은 그대로 남아 있어 <kbd>Return</kbd> / <kbd>Enter</kbd> 로 다시 확정할 수 있습니다.</li></ul>

<p align="center"><img src="img/label_dialog.png" width="220" alt="그림 3-4. 라벨 이름 입력창 ('p' 입력 → p 가 들어간 이름만 표시)"></p><p align="center"><sub>그림 3-4. 라벨 이름 입력창 ('p' 입력 → p 가 들어간 이름만 표시)</sub></p>

### 고정 라벨 (FIXED LABEL)

<ul><li>오른쪽 패널 맨 위의 체크박스를 켜고 이름을 적으면, 도형을 완성하는 즉시 입력창 없이 그 이름으로 추가됩니다. 같은 클래스를 연속으로 그릴 때 편합니다.</li><li>적용 중에는 입력칸이 초록색으로 강조됩니다. <kbd>Ctrl+L</kbd> 로 켜고 끄며(이름은 그대로 남음), 이름을 적은 뒤 <kbd>Enter</kbd> / <kbd>Esc</kbd> 로 이미지로 돌아옵니다.</li><li>체크와 이름은 다음 실행 때도 유지됩니다.</li></ul>

<p align="center"><img src="img/fixed_label.png" width="280" alt="그림 3-5. 고정 라벨 적용 중"></p><p align="center"><sub>그림 3-5. 고정 라벨 적용 중</sub></p>

<p>설정 &gt; 라벨링 &gt; <b>라벨링 완료 후 화면 자동 맞춤</b>(기본 켜짐)이 켜져 있으면 라벨을 확정할 때마다 이미지 전체가 보이도록 화면을 맞춥니다.</p>

## 4. 편집 모드

<p><kbd>E</kbd> 또는 툴바의 편집 모드 버튼으로 켜고 끕니다. 편집 모드에서 펜 버튼을 누르면 그리기로 돌아갑니다. 커서는 그리기 모드에서 십자, 편집 모드에서 화살표이며, 도형 위에 올리면 할 수 있는 동작에 맞게 바뀝니다(꼭짓점·변 핸들 = 이동 화살표, 폴리곤의 변 = 손가락, 몸통 = 손).</p>

### 선택

<table><tr><th>조작</th><th>동작</th></tr><tr><td>도형 클릭</td><td>그 도형만 선택. 하나만 선택하면 크기 조절용 점(핸들)이 나타납니다.</td></tr><tr><td><kbd>Ctrl</kbd>+클릭</td><td>선택에 넣기 / 빼기</td></tr><tr><td><kbd>Ctrl</kbd>+도형 끌기</td><td>복사해서 끌기(PPT와 같음). 선택한 라벨과 누른 라벨이 복사되고 원본은 그대로입니다. 조금만 움직이면 Ctrl+클릭, 제자리에 놓으면 복사하지 않습니다.</td></tr><tr><td>빈 곳에서 끌기</td><td>범위 선택: 점선 사각형 안에 <b>완전히 들어간</b> 도형만 선택. <kbd>Ctrl</kbd>+끌기는 기존 선택에 추가. 빈 곳 클릭 = 선택 해제</td></tr><tr><td><kbd>Ctrl+A</kbd></td><td>보이는 라벨 모두 선택 (숨긴 라벨·클래스는 제외)</td></tr><tr><td>ANNOTATIONS 표</td><td>표에서 행을 고르는 것도 같은 선택입니다(<kbd>Ctrl</kbd> / <kbd>Shift</kbd>+클릭).</td></tr></table>

<p align="center"><img src="img/edit_band.png" width="409" alt="그림 4-1. 빈 곳에서 끌어 범위 선택 (점선 안에 완전히 들어간 도형만 선택됨)"></p><p align="center"><sub>그림 4-1. 빈 곳에서 끌어 범위 선택 (점선 안에 완전히 들어간 도형만 선택됨)</sub></p>

<p align="center"><img src="img/edit_multi.png" width="389" alt="그림 4-2. 볼트 2개를 선택한 상태"></p><p align="center"><sub>그림 4-2. 볼트 2개를 선택한 상태</sub></p>

### 이동

<ul><li>선택한 도형의 몸통을 끌면 선택한 도형 전체가 같은 만큼 움직입니다(이미지 밖으로는 더 나가지 않음). 여러 개를 선택한 상태에서 끌지 않고 클릭만 하면 그 도형만 선택됩니다.</li><li><b><kbd>Shift</kbd>를 누른 채 끌면 한 방향으로만</b> 움직입니다. 시작점에서 더 많이 움직인 쪽(가로 또는 세로)만 반영됩니다. 끄는 도중 <kbd>Shift</kbd>를 누르거나 떼면 다음 마우스 움직임부터 적용됩니다.</li><li>끄는 중에 <kbd>Esc</kbd> 를 누르면 원래 위치로 돌아갑니다.</li></ul>

### 크기 조절 · 회전 · 꼭짓점

<table><tr><th></th><th>박스</th><th>OBB (회전 박스)</th><th>폴리곤</th></tr><tr><td>핸들 끌기</td><td>모서리 4 + 변 가운데 4로 크기 조절</td><td>꼭짓점 4로 크기 조절(맞은편 꼭짓점 고정, 직사각형 유지), 변 가운데 4로 한쪽 폭만 조절(맞은편 변·각도 고정, 두 변이 화면에서 모두 32px 이상일 때만 나옴)</td><td>꼭짓점 이동</td></tr><tr><td>회전</td><td>–</td><td>0–1번 변 바깥의 파란 핸들을 끌면 중심 기준 회전</td><td>–</td></tr><tr><td>앵커(0번)</td><td>–</td><td>꼭짓점 우클릭 = 그 꼭짓점을 0번으로, <kbd>Space</kbd> = 다음 꼭짓점으로</td><td>–</td></tr><tr><td>변 클릭</td><td>–</td><td>–</td><td>그 자리에 꼭짓점 추가 후 바로 끌 수 있음</td></tr><tr><td>꼭짓점 우클릭</td><td>–</td><td>(앵커 변경)</td><td>꼭짓점 삭제 (최소 3점은 남음)</td></tr><tr><td>더블클릭</td><td>이름 변경</td><td>이름 변경</td><td>이름 변경</td></tr></table>

<p align="center"><img src="img/edit_polygon.png" width="440" alt="그림 4-3. 폴리곤 하나를 선택: 꼭짓점 핸들"></p><p align="center"><sub>그림 4-3. 폴리곤 하나를 선택: 꼭짓점 핸들</sub></p>

<p align="center"><img src="img/edit_obb.png" width="460" alt="그림 4-4. OBB 하나를 선택: 꼭짓점·변 핸들, 0번 앵커(노랑), 파란 회전 핸들"></p><p align="center"><sub>그림 4-4. OBB 하나를 선택: 꼭짓점·변 핸들, 0번 앵커(노랑), 파란 회전 핸들</sub></p>

### 복사 · 붙여넣기 · 삭제

<ul><li><kbd>Ctrl+C</kbd>: 선택한 라벨 복사. 이미지를 바꿔도 남아 있어 <kbd>Ctrl+V</kbd> 로 다른 이미지에 붙여넣을 수 있습니다(이미지 크기가 다르면 좌표를 이미지 안으로 맞춤). 붙여넣은 라벨은 선택된 상태가 됩니다.</li><li>설정 &gt; 라벨링 &gt; <b>이미지 이동 시 이전 라벨 자동 복사</b>를 켜면 이미지를 옮길 때 이전 이미지의 라벨이 자동으로 복사되어 <kbd>Ctrl+V</kbd> 한 번으로 붙여넣을 수 있습니다. 직접 복사(<kbd>Ctrl+C</kbd>)한 뒤에는 바로 다음 이동 한 번만 그 복사본이 유지되고, 그다음 이동부터는 다시 직전 이미지의 라벨로 바뀝니다(라벨이 없는 이미지에서 옮기면 클립보드는 그대로).</li><li><kbd>Delete</kbd>: 선택한 라벨 삭제(확인창). ANNOTATIONS 표 우클릭 메뉴에도 Edit Label(이름 변경) · Delete Label · Hide/Show가 있습니다.</li></ul>

<p align="center"><img src="img/edit_table.png" width="320" alt="그림 4-5. 캔버스에서 고른 라벨은 ANNOTATIONS 표에서도 선택됨"></p><p align="center"><sub>그림 4-5. 캔버스에서 고른 라벨은 ANNOTATIONS 표에서도 선택됨</sub></p>

### 이름 바꾸기

<ul><li>도형을 더블클릭하면 그 라벨 하나의 이름을 바꿉니다.</li><li><b>여러 라벨을 한 번에</b>: 선택한 뒤 <kbd>F2</kbd>(편집 &gt; 선택한 라벨 이름 바꾸기). ANNOTATIONS 표에서 고른 것이면 편집 모드가 아니어도 됩니다. 표 우클릭 &gt; Edit Label은 우클릭한 행이 선택에 들어 있으면 선택 전체, 아니면 그 행만 바꿉니다.</li><li>입력창에는 고른 라벨의 이름이 모두 같으면 그 이름이, 다르면 빈칸이 들어 있습니다. 한 번에 바꾼 이름은 되돌리기(<kbd>Ctrl+Z</kbd> / <kbd>Backspace</kbd>) 한 번으로 모두 돌아옵니다. 폴더 전체는 2장의 클래스 이름 일괄 변경을 쓰세요.</li></ul>

### 되돌리기 / 다시 실행

<ul><li>되돌리기 <kbd>Ctrl+Z</kbd> / <kbd>Backspace</kbd>: 그리는 중이면 마지막 점, 아니면 마지막 라벨 변경을 되돌립니다. 다시 실행 <kbd>Ctrl+Y</kbd> / <kbd>Ctrl+Shift+Z</kbd>.</li><li>기록되는 변경: 라벨 추가, 붙여넣기, 이름 변경, 삭제, 끌기(이동·크기·회전), 꼭짓점 추가·삭제, 앵커 변경. 끌기 한 번 = 되돌리기 한 번.</li><li>최대 30단계이며 <b>다른 이미지로 이동하면 기록이 지워집니다.</b> 표시/숨김(눈 모양 칸, V)은 기록하지 않습니다.</li></ul>

## 5. 보기 기능

<table><tr><th>기능</th><th>방법</th></tr><tr><td>확대 / 축소</td><td>마우스 휠(커서 위치 기준, 1.25배씩 최대 20단계). 끝까지 축소하면 화면 맞춤.</td></tr><tr><td>화면 이동</td><td>마우스 가운데 버튼으로 끌기 (그리기·편집 모드 모두)</td></tr><tr><td>화면 맞춤</td><td>보기 &gt; 화면 맞춤 <kbd>Ctrl+F</kbd></td></tr><tr><td>전체화면</td><td>보기 &gt; 전체화면 <kbd>F11</kbd> (다시 누르면 들어가기 전 상태로)</td></tr><tr><td>모든 라벨 숨기기</td><td><kbd>V</kbd>: 현재 이미지 라벨을 하나라도 보이면 모두 숨기고, 모두 숨겨져 있으면 모두 보이기. 화면 위치·배율, 저장 내용은 그대로입니다.</td></tr><tr><td>라벨 하나 숨기기</td><td>ANNOTATIONS 표 맨 오른쪽 눈 모양 칸 클릭(숨겨도 저장에는 포함)</td></tr><tr><td>클래스 숨기기 · 색</td><td>LABELS 목록의 체크를 끄면 그 클래스를 숨깁니다(그리기·클릭 선택·모두 선택에서도 빠짐, 다른 이미지로 가도 유지). 우클릭 &gt; 색 변경... / 기본 색으로 — 색은 바로 저장되어 다음 실행에도 유지됩니다.</td></tr><tr><td>라벨 강조</td><td>그리기 모드에서 ANNOTATIONS 표의 행을 고르면 그 라벨을 파란 마스크로 강조합니다.</td></tr><tr><td>이름표</td><td>보기 &gt; 이름표 표시(기본 켜짐). 끄면 도형에 붙는 이름만 사라집니다. 설정 &gt; 표시에도 있습니다.</td></tr><tr><td>미니 뷰어</td><td>보기 &gt; 미니 뷰어 표시(기본 꺼짐). 확대했을 때만 왼쪽 위에 전체 이미지와 지금 보이는 범위가 나옵니다. 마우스가 가까이 오면 숨습니다. 라벨은 나오지 않습니다. 설정 &gt; 표시에도 있습니다. <b>Alt</b>를 누른 채 미니 뷰어를 클릭하거나 끌면 그 위치로 화면이 옮겨집니다(Alt를 누르는 동안은 숨지 않음).</td></tr><tr><td>십자선</td><td>보기 &gt; 십자선 표시. 색·두께·투명도·선 모양은 설정 &gt; 표시.</td></tr><tr><td>다크 / 라이트</td><td>보기 &gt; 다크 모드 (끄면 라이트). 다음 실행에도 유지됩니다.</td></tr><tr><td>전처리</td><td>설정 &gt; 라벨링 &gt; 전처리 패널 표시를 켜면 오른쪽에 PREPROCESS가 나타납니다. Contrast(대비) · Brightness(밝기) · Sharpening(선명도)은 화면 표시용이며 저장되는 좌표와 이미지에는 영향이 없습니다. PREPROCESS 맨 아래 <b>Reset</b> 버튼(그림 5-3)은 세 값을 기본값(대비 100 · 밝기 0 · 선명도 0)으로 되돌립니다.</td></tr><tr><td>원본 보기</td><td><kbd>P</kbd> 를 <b>누르고 있는 동안</b> 전처리 전 원본을 보여 줍니다(전처리 패널이 켜져 있고 값이 기본값이 아닐 때).</td></tr></table>

<p align="center"><img src="img/class_hidden.png" width="640" alt="그림 5-1. LABELS에서 bolt 체크를 끈 상태 (볼트 라벨이 숨겨짐)"></p><p align="center"><sub>그림 5-1. LABELS에서 bolt 체크를 끈 상태 (볼트 라벨이 숨겨짐)</sub></p>

<p align="center"><img src="img/crosshair.png" width="520" alt="그림 5-2. 마우스 십자선"></p><p align="center"><sub>그림 5-2. 마우스 십자선</sub></p>

<p align="center"><img src="img/preprocess.png" width="640" alt="그림 5-3. 전처리 패널 (대비·선명도를 올린 화면)"></p><p align="center"><sub>그림 5-3. 전처리 패널 (대비·선명도를 올린 화면)</sub></p>

<p align="center"><img src="img/main_light.png" width="640" alt="그림 5-4. 라이트 테마"></p><p align="center"><sub>그림 5-4. 라이트 테마</sub></p>

## 6. 이미지 목록

<ul><li><b>완료 n / N</b>: 라벨 파일이 있는 이미지 수. 모두 완료면 초록, 일부면 노랑, 하나도 없으면 빨강. 목록의 점은 완료(초록) / 미완료(회색)입니다.</li><li><b>현재 n / 전체</b>: 지금 연 이미지가 목록에서 몇 번째인지.</li><li><b>파일명 검색</b>: 목록에 보이는 이름의 일부(대소문자 무시, 하위 폴더 포함이면 sub1/ 같은 경로도)로 거릅니다. <kbd>Enter</kbd> / <kbd>Esc</kbd> 로 이미지 화면에 돌아옵니다(검색어는 유지).</li><li><b>전체 / 미완료 / 완료</b>: 완료 상태로 거릅니다. 저장하거나 라벨을 지우면 바로 다시 적용됩니다.</li><li><kbd>A</kbd> / <kbd>D</kbd> 는 검색·필터를 통과해 보이는 이미지로만 이동합니다. 더 없으면 상태바에 알립니다. 미완료 필터에서 저장해 빠진 이미지로는 돌아가지 않으므로, 다시 보려면 필터를 바꾸세요.</li><li>다른 프로그램이 라벨 파일을 만들었다면 폴더를 다시 열거나 라벨 저장 폴더를 다시 지정해야 완료 표시에 반영됩니다.</li></ul>

<p align="center"><img src="img/image_list.png" width="280" alt="그림 6-1. 미완료 필터: 라벨 파일이 없는 이미지만 보임"></p><p align="center"><sub>그림 6-1. 미완료 필터: 라벨 파일이 없는 이미지만 보임</sub></p>

## 7. COCO로 내보내기

<ul><li>파일 &gt; COCO로 내보내기... 는 지금 연 폴더의 이미지 <b>전체</b>의 라벨을 MS COCO JSON 파일 하나로 저장합니다(기본 이름 annotations.json).</li><li>디스크에 저장된 라벨 파일을 읽으므로, 저장하지 않은 변경이 있으면 먼저 저장 여부를 묻습니다.</li><li>박스와 폴리곤이 들어가고, <b>OBB(회전 박스)는 COCO가 지원하지 않아 제외</b>됩니다. 제외한 개수는 결과 창에 나옵니다.</li><li>카테고리 번호는 classes.txt 순서(1부터), 그 밖의 이름은 뒤에 이어 붙습니다.</li><li>파일 이름은 .json 으로 끝나야 하며, 이미지의 LabelMe 라벨 파일과 같은 이름은 쓸 수 없습니다.</li></ul>

<p align="center"><img src="img/coco_result.png" width="224" alt="그림 7-1. 내보내기 결과 (예시 폴더: 이미지 6장 중 라벨 있는 3장)"></p><p align="center"><sub>그림 7-1. 내보내기 결과 (예시 폴더: 이미지 6장 중 라벨 있는 3장)</sub></p>

## 8. 설정창과 단축키 보기

<p>툴바 맨 아래 톱니바퀴 또는 파일 &gt; 설정... 으로 엽니다. <b>확인</b>을 누르면 바로 적용·저장되고, 취소하면 아무것도 바뀌지 않습니다. AI판에는 라벨링 · 표시 · SAM · 마우스 · 단축키 탭이 있습니다(SAM 관련 설정은 10장).</p>

<p align="center"><img src="img/ai_settings_1.png" width="420" alt="그림 8-1. 설정 &gt; 라벨링 탭: 라벨 유형 · 저장 포맷 · 폴더(하위 폴더 포함, 하위 폴더 라벨 저장 방식) · 폴리곤 단순화 · 동작(자동 맞춤, 자동 저장, 이전 라벨 자동 복사, 전처리 패널)"></p><p align="center"><sub>그림 8-1. 설정 &gt; 라벨링 탭: 라벨 유형 · 저장 포맷 · 폴더(하위 폴더 포함, 하위 폴더 라벨 저장 방식) · 폴리곤 단순화 · 동작(자동 맞춤, 자동 저장, 이전 라벨 자동 복사, 전처리 패널)</sub></p>

<p align="center"><img src="img/ai_settings_2.png" width="420" alt="그림 8-2. 설정 &gt; 표시 탭: SAM 마스크 색·투명도 · 그리는 중 미리보기 색 · 이름표 · 미니 뷰어 · 마우스 십자선"></p><p align="center"><sub>그림 8-2. 설정 &gt; 표시 탭: SAM 마스크 색·투명도 · 그리는 중 미리보기 색 · 이름표 · 미니 뷰어 · 마우스 십자선</sub></p>

<p align="center"><img src="img/ai_settings_3.png" width="420" alt="그림 8-3. 설정 &gt; SAM 탭: SAM 모델 · 클릭 영역 확대"></p><p align="center"><sub>그림 8-3. 설정 &gt; SAM 탭: SAM 모델 · 클릭 영역 확대</sub></p>

<p align="center"><img src="img/ai_settings_4.png" width="420" alt="그림 8-4. 설정 &gt; 마우스 탭: 마우스 그림의 버튼마다 동작 고르기 · 기본값 복원"></p><p align="center"><sub>그림 8-4. 설정 &gt; 마우스 탭: 마우스 그림의 버튼마다 동작 고르기 · 기본값 복원</sub></p>

<p align="center"><img src="img/ai_settings_5.png" width="420" alt="그림 8-5. 설정 &gt; 단축키 탭: 명령마다 단축키 2칸 · 기본값 · 전체 기본값"></p><p align="center"><sub>그림 8-5. 설정 &gt; 단축키 탭: 명령마다 단축키 2칸 · 기본값 · 전체 기본값</sub></p>

### 표시 탭

<ul><li><b>그리는 중 미리보기 (박스·컨투어)</b>: 확정 전 도형의 색(기본 주황). 확정된 라벨은 클래스 색 그대로이고, 폴리곤 첫 꼭짓점과 OBB 0번 앵커는 노랑으로 고정입니다.</li><li><b>라벨 이름표 표시</b>(기본 켜짐) · <b>미니 뷰어 표시</b>(기본 꺼짐): 보기 메뉴와 같은 값입니다(5장).</li><li><b>마우스 십자선</b>: 표시 여부, 색(기본 초록), 두께(1~5px), 투명도, 선 모양(실선·점선).</li></ul>

### 마우스 탭

<ul><li>마우스 그림의 버튼마다 할 일을 고릅니다. 기본값은 모두 예전 동작이고, 오른쪽 아래 [기본값 복원]으로 되돌립니다.</li><li><b>주 버튼</b>(왼쪽)과 <b>휠 굴리기</b>(확대 · 축소)는 바꿀 수 없습니다.</li><li><b>보조 버튼</b>: 모드별 기본 동작(라벨링 = 마지막 점 지우기, 편집 = 꼭짓점: 회전 기준점(박스) / 삭제(폴리곤)) 또는 <b>모드별 기본 동작 + 끌면 화면 이동</b>. 켜면 우클릭을 누른 채 끌어 화면을 옮기고, 끌지 않고 놓으면 기본 동작을 놓을 때 합니다. SAM 도구의 제외 점은 그대로입니다.</li><li><b>휠 클릭</b>: 끌지 않고 클릭만 하면 고른 명령(되돌리기 · 다시 실행 · 라벨 확정 · 이전/다음 이미지 · 화면 맞춤 · 편집 모드 전환 · SAM ↔ 수동 전환)을 합니다. <b>휠 끌기로 화면 이동</b>(기본 켬)을 끄면 휠을 눌러 끌어도 화면이 움직이지 않습니다.</li><li><b>휠 좌우(가로 스크롤)</b>: 휠을 좌우로 기울이거나 엄지 휠을 돌릴 때. 없음(기본) · 좌우 화면 이동 · 이전/다음 이미지(한 칸에 한 장, 오른쪽 = 다음, <kbd>A</kbd> / <kbd>D</kbd> 와 같음).</li><li><b>옆 버튼(뒤로 · 앞으로)</b>: 기본 되돌리기 · 다시 실행. 라벨 확정, 이전/다음 이미지, 원본 보기(누르는 동안), 화면 맞춤, 편집 모드 전환, SAM ↔ 수동 전환, 사용 안 함도 고를 수 있습니다. 이미지 화면 · 목록 · 패널 어디서나 동작합니다(글 입력칸 제외).</li><li>왼손잡이는 Windows 설정 &gt; 마우스에서 기본 단추를 바꾸세요(앱은 Windows 설정을 따릅니다). 마우스 프로그램(Logi Options 등)이 버튼을 다른 기능으로 바꿔 두었으면 동작하지 않을 수 있습니다.</li></ul>

### 단축키 탭

<ul><li>칸을 누르고 원하는 키를 누르면 바뀝니다(한 칸에 조합 1개, 예: Ctrl+Shift+S, F2). 칸의 ⓧ로 비웁니다.</li><li>다른 명령과 겹치는 키는 넣지 않고 어느 명령과 겹치는지 아래에 빨간 글씨로 알려 줍니다. 한 글자 키는 Shift와 함께 눌러도 동작하므로, 예를 들어 A를 쓰는 명령이 있으면 다른 명령에 Shift+A를 줄 수 없습니다.</li><li>[기본값]은 그 명령만, [전체 기본값]은 모든 명령을 기본 키로 되돌립니다. 바꾼 키는 메뉴·툴팁에도 바로 반영됩니다.</li><li>고정 라벨·검색 입력칸에 글자를 입력하는 중에는 입력이 우선이라 한 글자 단축키가 동작하지 않습니다.</li></ul>

### 단축키 보기

<p>보기 &gt; 단축키 보기... 는 지금 쓰는 단축키 전체를 표로 보여 줍니다. 창을 띄운 채 작업할 수 있고, 설정에서 키를 바꾸면 바로 갱신됩니다.</p>

### 사용법 안내

<p>처음 켤 때 한 번 뜨는 사용법 안내 창은 보기 &gt; 사용법 안내... 로 다시 열 수 있습니다. 장마다 지금 화면에서 쓸 버튼 위치를 노란 테두리와 번호로 보여 주고, 그리기·편집 장은 [예시 보기]로 짧은 움직이는 그림을 보여 줍니다.</p>

<p align="center"><img src="img/ai_shortcut_help.png" width="340" alt="그림 8-6. 단축키 보기 창 (기본값)"></p><p align="center"><sub>그림 8-6. 단축키 보기 창 (기본값)</sub></p>

## 9. 단축키 전체 표와 자주 묻는 문제

### 단축키 (기본값)

<p>설정 &gt; 단축키에서 바꿀 수 있고, 한 글자 키는 Shift와 함께 눌러도 동작합니다. Return은 키보드의 Enter, Enter는 숫자 키패드의 Enter입니다. '—'는 기본 단축키가 없는 명령(메뉴·툴바로 실행)입니다.</p>

<table><tr><th>명령</th><th>단축키</th></tr><tr><td>폴더 열기</td><td><kbd>Ctrl+O</kbd></td></tr><tr><td>라벨 저장 폴더</td><td>—</td></tr><tr><td>저장</td><td><kbd>Ctrl+S</kbd></td></tr><tr><td>COCO로 내보내기</td><td>—</td></tr><tr><td>이전 이미지</td><td><kbd>A</kbd></td></tr><tr><td>다음 이미지</td><td><kbd>D</kbd></td></tr><tr><td>설정</td><td>—</td></tr><tr><td>라벨 확정</td><td><kbd>Return / Enter</kbd></td></tr><tr><td>되돌리기</td><td><kbd>Ctrl+Z / Backspace</kbd></td></tr><tr><td>다시 실행</td><td><kbd>Ctrl+Y / Ctrl+Shift+Z</kbd></td></tr><tr><td>취소</td><td><kbd>Esc</kbd></td></tr><tr><td>라벨 삭제</td><td><kbd>Delete</kbd></td></tr><tr><td>선택한 라벨 이름 바꾸기</td><td><kbd>F2</kbd></td></tr><tr><td>클래스 이름 일괄 변경</td><td>—</td></tr><tr><td>복사</td><td><kbd>Ctrl+C</kbd></td></tr><tr><td>붙여넣기</td><td><kbd>Ctrl+V</kbd></td></tr><tr><td>모두 선택 (편집 모드)</td><td><kbd>Ctrl+A</kbd></td></tr><tr><td>OBB 앵커 회전</td><td><kbd>Space</kbd></td></tr><tr><td>고정 라벨 켜기/끄기</td><td><kbd>Ctrl+L</kbd></td></tr><tr><td>편집 모드</td><td><kbd>E</kbd></td></tr><tr><td>SAM 자동 라벨링</td><td>—</td></tr><tr><td>수동 그리기</td><td>—</td></tr><tr><td>SAM / 수동 전환</td><td><kbd>M</kbd></td></tr><tr><td>폴리곤 (Segmentation)</td><td>—</td></tr><tr><td>사각형 (Bounding Box)</td><td>—</td></tr><tr><td>회전 박스 (OBB)</td><td>—</td></tr><tr><td>모든 라벨 숨기기/보이기</td><td><kbd>V</kbd></td></tr><tr><td>화면 맞춤</td><td><kbd>Ctrl+F</kbd></td></tr><tr><td>전체화면</td><td><kbd>F11</kbd></td></tr><tr><td>다크 모드</td><td>—</td></tr><tr><td>십자선 표시</td><td>—</td></tr><tr><td>이름표 표시</td><td>—</td></tr><tr><td>미니 뷰어 표시</td><td>—</td></tr><tr><td>단축키 보기</td><td>—</td></tr><tr><td>사용법 안내</td><td>—</td></tr><tr><td>원본 보기 (누르는 동안)</td><td><kbd>P</kbd></td></tr></table>

### 마우스

<table><tr><th>조작</th><th>동작</th></tr><tr><td>왼쪽 클릭 / 끌기</td><td>그리기: 점 찍기 · 박스 끌기 / 편집: 선택 · 이동 · 핸들 · 범위 선택 / SAM: 포함 점</td></tr><tr><td>오른쪽 클릭</td><td>그리기: 마지막 점 취소 / 편집: OBB 꼭짓점 → 앵커, 폴리곤 꼭짓점 삭제 (설정 마우스 탭에서 끌면 화면 이동을 더할 수 있음) / SAM: 제외 점 (설정과 관계없이 항상)</td></tr><tr><td>더블클릭</td><td>그리기: 폴리곤 닫기 / 편집: 그 라벨 하나의 이름 변경</td></tr><tr><td>휠</td><td>확대 / 축소 (Alt+휠도 같음)</td></tr><tr><td>가운데 버튼 끌기</td><td>화면 이동 (설정 마우스 탭에서 끌기를 끄거나, 클릭만 했을 때의 명령을 고를 수 있음)</td></tr><tr><td>휠 좌우 · 엄지 휠</td><td>기본 없음. 설정 마우스 탭에서 좌우 화면 이동 또는 이전/다음 이미지</td></tr><tr><td>옆 버튼 (뒤로 · 앞으로)</td><td>기본: 되돌리기 · 다시 실행. 설정의 마우스 탭에서 바꿀 수 있습니다. 이미지 화면 · 목록 · 패널 어디서나, 편집 모드에서도 동작합니다(글 입력칸 제외).</td></tr><tr><td><kbd>Ctrl</kbd>+클릭 · <kbd>Ctrl</kbd>+끌기</td><td>편집: 선택에 넣기/빼기 · 도형을 끌면 복사, 빈 곳을 끌면 범위를 기존 선택에 추가</td></tr><tr><td><kbd>Shift</kbd>+끌기</td><td>편집: 가로 또는 세로 한 방향으로만 이동</td></tr></table>

### 자주 묻는 문제

<p><b>Q. 단축키(A, D, E 등)가 안 먹어요.</b></p><p>A. 고정 라벨이나 파일명 검색 입력칸에 커서가 있으면 글자 입력이 우선입니다. <kbd>Enter</kbd> 또는 <kbd>Esc</kbd> 로 이미지 화면에 돌아오거나 이미지를 한 번 클릭하세요.</p>

<p><b>Q. 라벨이 화면에 안 보여요.</b></p><p>A. <kbd>V</kbd> 로 모두 숨겼거나, ANNOTATIONS의 눈 모양 칸 또는 LABELS 체크가 꺼져 있는지 확인하세요.</p>

<p><b>Q. OBB를 고르니 저장 포맷이 YOLO TXT로 바뀌었어요.</b></p><p>A. 정상입니다. OBB는 YOLO TXT로만 저장되고, 다른 모드로 돌아가면 원래 포맷으로 돌아갑니다.</p>

<p><b>Q. 폴리곤·OBB 버튼이 눌리지 않아요.</b></p><p>A. 저장 포맷이 Pascal VOC이면 박스만 쓸 수 있습니다. 설정 &gt; 라벨링에서 포맷을 바꾸세요.</p>

<p><b>Q. P 를 눌러도 원본이 안 보여요.</b></p><p>A. 전처리 패널이 켜져 있고 슬라이더 값이 기본값과 다를 때만 동작합니다.</p>

<p><b>Q. 되돌리기가 안 돼요.</b></p><p>A. 다른 이미지로 이동하면 되돌리기 기록이 지워집니다. 이동 전에 확인하세요.</p>

<p><b>Q. 다른 곳에서 만든 라벨 파일이 완료로 안 나와요.</b></p><p>A. 폴더를 다시 열면(또는 라벨 저장 폴더를 다시 지정하면) 다시 확인합니다.</p>

<p><b>Q. 설정은 어디에 저장되나요?</b></p><p>A. Windows 레지스트리 HKCU\Software\AutoLabelling\AutoLabelling 에 저장되며, 수동 전용 판 설정과 섞이지 않습니다.</p>

<p><b>Q. SAM 버튼을 누르니 'SAM 모델 없음'이 떠요.</b></p><p>A. 모델을 아직 받지 않았습니다. 설정 &gt; SAM 에서 모델을 고르면 내려받습니다(10장).</p>

<p><b>Q. SAM이 작은 결함을 잘 못 잡아요.</b></p><p>A. 설정 &gt; SAM 의 클릭 영역 확대를 256 px 또는 자동으로 바꿔 보세요.</p>

## 10. SAM 자동 라벨링 (AI판)

<p>SAM(Segment Anything)은 물체 위를 클릭하면 그 물체의 모양(마스크)을 찾아 주는 AI 모델입니다. 점 몇 개로 폴리곤·박스·OBB 라벨을 만들 수 있습니다. 이 장의 내용은 AI판(MV Auto Labeling)에만 있습니다.</p>

### SAM 도구 켜기

<ul><li>툴바의 SAM 버튼 또는 도구 &gt; SAM 을 누릅니다. 펜(수동 그리기) 버튼을 누르면 직접 그리기로 돌아갑니다.</li><li><kbd>M</kbd> 를 누를 때마다 SAM ↔ 수동이 바뀝니다. 설정 &gt; 마우스에서 옆 버튼이나 휠 클릭에 <b>SAM ↔ 수동 전환</b>을 줄 수도 있습니다(8장).</li><li>상태바의 도구 칸에 지금 도구(SAM / Manual)가 보입니다. 편집 모드(4장)는 SAM에서도 똑같이 씁니다.</li></ul>

### 클릭해서 라벨 만들기

<table><tr><th>조작</th><th>동작</th></tr><tr><td>왼쪽 클릭</td><td><b>포함 점</b>: 라벨에 넣을 물체 위를 클릭합니다. 찍을 때마다 마스크가 다시 계산됩니다.</td></tr><tr><td>오른쪽 클릭</td><td><b>제외 점</b>: 마스크에서 빼고 싶은 곳을 클릭합니다. SAM 도구에서는 설정 &gt; 마우스의 보조 버튼 설정과 관계없이 항상 제외 점입니다.</td></tr><tr><td><kbd>Return</kbd> / <kbd>Enter</kbd></td><td>확정: 라벨 이름 입력창이 뜹니다(고정 라벨이 켜져 있으면 바로 그 이름으로 추가).</td></tr><tr><td><kbd>Ctrl+Z</kbd> / <kbd>Backspace</kbd></td><td>마지막 점 취소</td></tr><tr><td><kbd>Esc</kbd></td><td>찍은 점과 마스크 모두 취소</td></tr><tr><td><kbd>Space</kbd></td><td>OBB 모드에서 미리보기 사각형의 0번 꼭짓점(앵커)을 다음 꼭짓점으로</td></tr></table>

<p>처음 SAM을 쓸 때나 이미지를 옮길 때 이미지를 모델에 넣는 계산(인코딩)이 있어 잠깐 기다릴 수 있습니다.</p>

### 라벨 유형별 결과

<table><tr><th>라벨 유형</th><th>확정하면</th></tr><tr><td>폴리곤</td><td>마스크의 윤곽선을 폴리곤으로 만듭니다. 마스크가 여러 조각이면 조각마다 폴리곤이 하나씩 생깁니다. 점이 너무 많으면 설정 &gt; 라벨링의 <b>폴리곤 단순화 ε</b>(px)를 올립니다(0 = 단순화 안 함).</td></tr><tr><td>박스</td><td>마스크를 감싸는 가장 작은 가로·세로 박스</td></tr><tr><td>회전 박스 (OBB)</td><td>마스크를 감싸는 가장 작은 회전 사각형. 확정 전에 미리보기로 보이고, <kbd>Space</kbd> 로 0번 꼭짓점을 고릅니다.</td></tr></table>

### 모델 받기와 고르기

<ul><li>설정 &gt; SAM &gt; <b>SAM 모델</b>에서 고릅니다. ONNX는 CPU에서, PyTorch는 GPU(CUDA)가 있으면 GPU에서 실행합니다. GPU가 없어도 동작합니다. 작은 모델(Tiny/Small)일수록 빠르고 큰 모델일수록 정확합니다.</li><li>고른 모델 파일이 없으면 크기를 알려 주고 확인을 받은 뒤 내려받습니다(진행률 표시, 취소 가능, 받은 뒤 크기·해시 확인). 모델을 바꾸면 바로 교체되고, 불러오지 못하면 기존 모델을 계속 씁니다.</li><li>인터넷이 안 되는 PC는 모델 파일을 직접 넣습니다. 넣을 폴더는 'SAM 모델 없음' 안내 창에 나옵니다.</li></ul>

### 클릭 영역 확대

<ul><li>설정 &gt; SAM &gt; <b>클릭 영역 확대</b>: 끔(전체 이미지, 기본) · 자동(지금 화면에 보이는 영역 크기) · 256 / 384 / 512 / 768 / 1024 px.</li><li>켜면 클릭한 곳 주변만 잘라 SAM에 넣으므로 작은 결함이 크게 보여 잘 잡힙니다. 대신 영역보다 큰 물체는 잘릴 수 있습니다. 점을 여러 개 찍으면 모든 점이 들어가도록 영역이 넓어집니다.</li></ul>

### 마스크 색 · 투명도

<p>설정 &gt; 표시 &gt; <b>SAM 마스크</b>에서 확정 전 마스크의 색(기본 파랑)과 투명도를 바꿉니다.</p>

### 모델이 없을 때

<ul><li>모델이 없거나 불러오지 못하면 'SAM 모델 없음' 안내 뒤 수동 도구로 시작합니다. 직접 그리기·편집·저장은 모두 됩니다.</li><li>그 상태에서 SAM 버튼을 누르면 설정 &gt; SAM 을 열지 묻습니다. 모델을 받으면 프로그램을 다시 켜지 않아도 바로 SAM을 쓸 수 있습니다.</li></ul>

<p align="center"><img src="img/ai_settings_3.png" width="420" alt="그림 10-1. 설정 &gt; SAM 탭"></p><p align="center"><sub>그림 10-1. 설정 &gt; SAM 탭</sub></p>
