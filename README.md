# 일조검토 (Iljo)

![시간에 따라 바뀌는 동지일 그림자 / Winter-solstice shadows through the day](images/shadows.gif)

[한국어](#한국어) · [English](#english)

---

## 한국어

설계 중인 공동주택 단지에서 층수와 배치를 바꿔 가며 세대별 동지일 일조(수인한도)를 바로 확인하고, 확정한 안은 심의용 PPT와 엑셀로 뽑는 Windows 프로그램입니다.

> **자체 계산 프로그램이며 인증 프로그램이 아닙니다.** 결과는 설계 검토용 참고 자료로 쓰고, 제출 전에 직접 확인하세요.

### 내려받기

[Releases](../../releases/latest)에서 `iljo-<판>.zip`을 받으세요.

### 필요한 것

- Windows 10 또는 11, 64비트
- Microsoft Edge WebView2 런타임(Windows 11과 대부분의 Windows 10에 이미 있습니다. 없으면 처음 실행할 때 안내합니다)
- 화면 1280 × 720 이상

### 실행

1. 받은 zip을 마우스 오른쪽 단추 → <strong>[압축 풀기]</strong>로 풉니다(zip 안에서 바로 실행하지 마세요).
2. 푼 폴더의 `Iljo.exe`를 두 번 누릅니다. 설치는 없습니다.
3. 파란 **'Windows의 PC 보호'** 창이 뜨면 <strong>[추가 정보] → [실행]</strong>을 누릅니다. 코드 서명을 하지 않아 처음 실행할 때 뜹니다.

### 사용법

아래 사진은 서울의 한 대단지 배치를 참고해 대략 그린 **예시 도면**(탑상형 16개 동, 27~29층)으로 찍었습니다. 실제 단지와 다르며, 결과도 실제 일조와 관계없습니다. 같은 도면을 [예시/예시-단지.dxf](예시/예시-단지.dxf)로 받아 직접 해 볼 수 있습니다.

**1. 도면이나 모델 불러오기** — 위쪽 <strong>[모델 불러오기]</strong>로 CAD 배치도(DXF)나 스케치업 모델(DAE)을 엽니다. 도면이면 동 외곽선·호 라인·층수·측정점을 읽어 3D로 세우고 바로 계산합니다. 왼쪽에 동마다 만족 세대 수, 아래 줄에 전체 만족률과 경계 세대가 나옵니다.

![도면을 불러온 화면](images/01-overview.png)

**2. 도면 없이 평면 위에 직접 그리기** — 일조 레이어를 그린 도면이 없으면 위쪽 <strong>[평면 깔기]</strong>로 배치도(DXF, PNG·JPG)를 깔고, 3D 위쪽 <strong>[동 그리기]</strong>로 외곽선 모서리를 차례로 누릅니다. 닫으면 바로 매스가 서고 계산합니다. 그리는 동안은 원근 없는 평면으로 보이고 깐 평면 선이 매스 위에 겹쳐 보여서, 지붕 위 옥탑 선도 보면서 그릴 수 있습니다. 점은 평면 선의 끝점과 선 위에 달라붙고(이미 그린 매스에는 붙지 않습니다), Shift를 누르면 직각, 숫자를 치고 Enter를 누르면 그 길이로 찍힙니다. <strong>[주변 건물]</strong>·<strong>[옥탑]</strong>도 같은 방법이고, 잘못 그린 것은 <strong>[지우기]</strong>를 누르고 두 번 눌러 지웁니다.

![평면을 깔고 동과 옥탑을 그리는 화면](images/06-draw.png)

**3. 그림자 보기** — 3D 아래 시간 막대를 끌면 동지일 그 시각의 그림자가 보입니다(맨 위 움직이는 그림). 측정점은 만족이면 초록, 불만족이면 빨강입니다. [아이소]·[평면]·[남측 정면]으로 시점을 바꿉니다.

**4. 호 라인과 층수 정하기** — 왼쪽 목록에서 호 라인을 누르면 오른쪽에 층수, 창 방향, 펜트하우스(맨 위층 옆 라인 합치기)가 나옵니다. 층수는 왼쪽 목록의 −/+로도 바꾸고, 바꾸면 바로 다시 계산합니다.

![호 라인 패널](images/02-line.png)

**5. 세대 결과 보기** — 3D에서 측정점을 누르면 그 세대의 연속·총 일조 시간, 08~16시 중 해가 드는 시간 막대, 가장 오래 가린 동이 나옵니다.

![세대 패널](images/03-household.png)

**6. 결과표** — 아래 <strong>[결과표]</strong>를 누르면 동별 합계와 층 × 호 표가 새 창으로 열립니다. <strong>[안 복제]</strong>·<strong>[안 비교]</strong>로 배치안 여러 개를 비교할 수도 있습니다.

![결과표](images/04-results.png)

**7. 보고서 내보내기** — <strong>[PPT]</strong>는 계산 근거(태양 위치 표·궤적), 현황, 일영도 9컷, 동별 세대 결과 표를 만들고, <strong>[엑셀]</strong>은 요약·동별·세대 목록 시트를 만듭니다. 합계에서 빠지는 동·라인이나 다시 볼 세대가 있으면 노란 '확인할 것' 띠에 나오고, 내보낼 때 한 번 더 묻습니다.

![PPT 보고서 예: 계산 근거, 현황, 일영도, 세대별 결과](images/05-report.png)

자세한 사용법은 zip 안의 `사용 안내.pdf`, CAD 도면을 그리는 법(레이어 이름, 층수 글자 등)은 `CAD\CAD 입력 안내.pdf`에 있습니다.

### 계산 기준

동지일, 1분 간격으로 08~16시를 봅니다. 연속 2시간(09~15시) 또는 총 4시간(08~16시)이면 만족입니다. 측정점은 거실 창 중앙(바닥 + 1.2 m, 벽에서 5 cm 바깥)이고, 창 정면 좌우 90° 안의 해만 셉니다. 진태양시가 기본이며 표준시를 고를 수 있습니다.

### 인터넷과 자료

계산은 PC 안에서만 하고, 모델과 주소를 인터넷으로 보내지 않습니다.

### 오픈소스

이 프로그램에 쓴 오픈소스와 라이선스는 [오픈소스 고지](오픈소스-고지.txt)에 있습니다(zip 안에도 `오픈소스 고지.txt`로 들어 있습니다).

---

## English

A Windows program for apartment-complex design in Korea. Change building heights and layouts and see each unit's sunlight hours on the winter solstice right away (the "tolerance limit" test used in Korean sunlight-right reviews), then export the final scheme to PowerPoint and Excel for design review submissions.

> **This is an in-house calculation, not a certified program.** Use the results as reference material for design review and check them yourself before submitting.

The program's screens, guides and reports are in Korean.

### Download

Get `iljo-<version>.zip` from [Releases](../../releases/latest).

### Requirements

- Windows 10 or 11, 64-bit
- Microsoft Edge WebView2 Runtime (already present on Windows 11 and most Windows 10 PCs; the program tells you on first run if it is missing)
- A screen of 1280 × 720 or larger

### Run

1. Right-click the zip → **Extract All** (do not run it from inside the zip).
2. Double-click `Iljo.exe` in the extracted folder. No installation is needed.
3. If the blue **"Windows protected your PC"** window appears, click **More info → Run anyway**. It appears on first run because the program is not code-signed.

### How to use

The pictures below use an **example drawing**, roughly sketched after the layout of a large complex in Seoul (16 tower buildings, 27–29 floors). It is not the real complex, and the results say nothing about its actual sunlight. You can try the same drawing yourself: [예시/예시-단지.dxf](예시/예시-단지.dxf).

**1. Load a drawing or model** — Open a CAD site plan (DXF) or a SketchUp model (DAE) with **[모델 불러오기]** (Load model) at the top. From a drawing the program reads building outlines, unit lines, floor counts and measuring points, raises the buildings in 3D and calculates at once. The left list shows passing units per building; the bottom bar shows the overall pass rate and borderline units.

![The program after loading the example drawing](images/01-overview.png)

**2. Or draw on a site plan** — Without a drawing on the sunlight layers, lay a site plan (DXF, PNG or JPG) with **[평면 깔기]** (Lay plan) and click the corners of a building outline after **[동 그리기]** (Draw building). Closing the outline raises the mass and calculates at once. While drawing, the view is a true plan without perspective and the plan's lines show on top of the masses, so you can trace rooftop outlines too. Points snap to the ends and edges of the plan's lines (not to masses already drawn); hold Shift for right angles, or type a length and press Enter. **[주변 건물]** (Surrounding building) and **[옥탑]** (Rooftop) work the same way, and **[지우기]** (Erase) removes a drawn shape on a second click.

![Drawing buildings and a rooftop on a laid site plan](images/06-draw.png)

**3. Watch the shadows** — Drag the time bar under the 3D view to see the shadows at that time on the winter solstice (the animation at the top). Measuring points are green when the unit passes and red when it fails. Switch views with [아이소] (isometric), [평면] (plan) and [남측 정면] (south elevation).

**4. Set unit lines and floors** — Click a unit line in the left list to see its floor count, window direction and penthouse option (merge the top-floor units of neighbouring lines) on the right. Floors can also be changed with −/+ in the left list; the program recalculates right away.

![Unit line panel](images/02-line.png)

**5. Check a unit** — Click a measuring point in 3D to see that unit's continuous and total sunlight, a bar of sunlit time from 08:00 to 16:00, and the buildings that block it longest.

![Unit panel](images/03-household.png)

**6. Results table** — **[결과표]** (Results) at the bottom opens totals per building and a floor × line table in a new window. **[안 복제]** (Duplicate scheme) and **[안 비교]** (Compare schemes) let you compare several layouts.

![Results table](images/04-results.png)

**7. Export reports** — **[PPT]** builds the calculation basis (sun position table and path), an overview, shadow diagrams at 9 times, and per-building unit tables; **[엑셀]** (Excel) builds summary, per-building and unit-list sheets. Anything that would be left out of the totals, or units worth a second look, appear in the yellow "to check" bar, and the program asks once more before exporting.

![Example PPT pages: calculation basis, overview, shadow diagrams, per-unit results](images/05-report.png)

The full guide is `사용 안내.pdf` in the zip, and how to draw CAD input (layer names, floor-count text, etc.) is in `CAD\CAD 입력 안내.pdf`.

### Calculation basis

Winter solstice, 08:00–16:00 at 1-minute steps. A unit passes with 2 continuous hours (09:00–15:00) or 4 hours in total (08:00–16:00). The measuring point is the centre of the living-room window (1.2 m above the floor, 5 cm outside the wall), counting only sun within 90° either side of the window's facing direction. Apparent solar time by default; standard time can be chosen.

### Privacy

All calculation runs on your PC. Models and addresses are never sent over the internet.

### Open source

The open-source components and their licenses are listed in [오픈소스-고지.txt](오픈소스-고지.txt) (also included in the zip as `오픈소스 고지.txt`).
