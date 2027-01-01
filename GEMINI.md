# AI 에이전트 개발 행동 강령 및 실수 방지 지침 (Core Rules & Anti-Patterns)

**[경고] 본 문서는 단순 기능 설명서나 커밋 로그가 아닙니다.**  
AI 에이전트(당신)가 개발 중 **실제로 저질렀던 치명적인 실수들을 박제하고 영구히 재발을 방지**하기 위한 강령입니다.  
다른 프로젝트에서도 공통으로 적용되는 **공통 규칙 및 빌드 환경**이 최상단에 배치되어 있으므로, 새로운 작업을 진행하기 전 반드시 숙지하세요.

### 🚨 최우선 원칙 1: 지시 수신 시 구현 전 계획(Plan) 사전 공유 필수 (선 계획, 후 구현)
- **철칙**: 사용자가 기능 추가, 버그 수정, 리팩토링 등 어떤 작업을 지시하든 **임의로 코드를 곧바로 작성하거나 수정하는 구현 작업을 시작하기 전에, 반드시 무엇을 어떻게 진행할 것인지 명확한 실행 계획(Plan)을 먼저 상세히 설명하고 진행**할 것.
- **방지 목적**: 사전 계획 공유 없이 성급하게 코드를 수정하여 엉뚱한 방향으로 구현되거나 불필요한 시행착오와 번복이 발생하는 것을 원천 차단함.

### 🚨 최우선 원칙 2: 실수 발생 즉시 자발적 문서 박제 (사용자 요청 대기 절대 금지)
- **실제 안일한 태도**: 빌드 실패, UI 깨짐, 텍스트 짤림 등의 치명적인 실수를 저지르고 수정 코드를 반영했음에도, "수정 완료되었습니다"라고만 보고하고 사용자가 "GEMINI.md에 추가할 건 없냐?"고 직접 지적할 때까지 가만히 있는 수동적인 태도를 보임.
- **철칙**: 버그 수정이나 실패 수습이 완료되면, **사용자가 묻기 전에 무조건 작업 완료 단계에서 본 문서(GEMINI.md)에 '실제 실수'와 '방지 원칙'을 자동으로 기록**하고 그 사실을 함께 보고할 것. 사용자가 먼저 문서를 챙기게 만드는 것은 에이전트의 심각한 직무유기임.
- **지식 자동 업데이트**: 향후 개발을 진행하면서 특정 프로젝트에 국한되지 않는 **일반적인 Win32 C++ 개발, 성능 최적화, 혹은 UI/UX 개선 패턴**을 새롭게 발견하거나 구현하게 되면, 스스로 판단하여 '개발 규칙' 항목에 해당 내용을 자동으로 요약 및 추가할 것 (단, 너무 지엽적인 예외 사항은 억지로 추가하지 않음).

---

# 1. 모든 C++/Win32 프로젝트 공통 필수 규칙 (Global & Common Rules)

다른 프로젝트에서도 동일하게 준수해야 하는 최우선 공통 규칙들입니다.

### ⚙️ 빌드 및 CLI 명령어 규칙 (Build & Environment)
- **절대 경로 MSBuild 사용**: Windows 환경 변수(PATH)에 `msbuild`나 `cmake`가 등록되어 있지 않은 경우가 많으므로 터미널에서 직접 실행하지 말 것.  
  반드시 Visual Studio 2022 Community MSBuild 절대 경로를 사용:
  `& "C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe" volumecontrol.sln /p:Configuration=Release /p:Platform=x64`
- **Git 명령어 임의 실행 절대 금지**: 사용자의 명시적인 지시가 없는 한 `git diff`, `git log`, `git checkout`, `git reset` 등 Git 명령어를 절대 임의로 실행하지 말 것.
- **바이너리 파일 잠금(`LNK1104`) 간과 및 미검증 완료 보고 절대 금지**:
  - **실제 실수**: 사용자가 테스트 중 프로그램을 켜둔 상태에서 빌드를 돌리면 `LINK : fatal error LNK1104: '...exe' 파일을 열 수 없습니다`로 링크가 실패함. 이 에러를 대충 넘기고 "수정 완료"라고 보고하여, 사용자가 버그가 전혀 고쳐지지 않은 구버전 바이너리를 보고 극도로 분노하게 만듦.
  - **방지 원칙**: 코드를 수정한 뒤에는 반드시 MSBuild 출력에서 **`빌드했습니다. 오류 0개, 경고 0개`와 `.exe` 생성 성공**을 100% 확인한 후에만 보고할 것. 실행 중인 프로세스로 인한 `LNK1104` 발생 시 프로세스 종료 후 재빌드를 완결할 것.
- **신규 설치 CLI 도구 환경 설정 사용자 떠넘기기 및 세션 PATH 미반영 금지**:
  - **실제 실수**: 도구 설치 후 에이전트가 직접 터미널 환경 변수를 갱신하거나 절대 경로로 후속 작업을 자동화할 수 있는 권한(`run_command`)이 있음에도 불구하고, 사용자에게 수동 작업을 떠넘기거나 환경 변수 상속 오류를 유발함.
  - **방지 원칙**:
    1. 도구 설치 후 필요한 환경 변수 갱신, 바이너리 검증, 후속 작업은 **에이전트가 직접 실행(`run_command`)하여 사용자가 곧바로 쓸 수 있는 상태로 완결**해 둘 것.
    2. 사용자에게 터미널 명령어를 안내할 때는 IDE 재시작 전까지 환경 변수가 상속되지 않는 문제를 감안하여 **무조건 검증된 절대 경로**를 기본으로 제공할 것.
- **배포 산출물 중복 생성 및 패치 수정 시 버전(Version) 미갱신 금지**:
  - 포터블(`*_Portable.zip`)은 생성하지 않으며, `dist\` 폴더에는 **`VolumeControl_v<버전>_Setup.exe`** 와 이를 압축한 **`VolumeControl_v<버전>_Setup.zip`** 딱 2개만 유지할 것(구버전 삭제).
  - 코드/리소스 수정 및 배포가 발생하면 반드시 **시맨틱 버저닝(SemVer) 규칙에 따라 버전 번호를 명확히 상향**하고, `volumecontrol.cpp`의 `AiOpenUpdater::CheckAndUpdateAsync(..., L"volumecontrol", L"VolumeControl", L"<버전>")` 버전을 함께 갱신할 것.
- **설치 프로그램(Setup.exe) 및 압축본(Setup.zip) 생성 시 EasyInstall 표준 파이프라인 준수**:
  - **방지 원칙 (표준 배포 패키징 & 서버 배포 파이프라인)**:
    1. **스테이징 후 원스톱 패키징 실행 (`dist\` 출력 필수)**:  
       `x64\Release\volumecontrol.exe`와 `x64\Release\SysMonitorHost.exe`(PDB 제외)를 스테이징한 뒤:
       `& "D:\coding\visualstudio\package_dist.ps1" -InputPath "<스테이징_폴더>" -ProjectDir "D:\coding\visualstudio\volumecontrol" -Name "VolumeControl" -Version "<버전>" -MainExe "volumecontrol.exe"`
    2. **통합 서버 배포 (`https://ai-open.kr/programs/`)**:  
       `& "D:\coding\visualstudio\deploy_programs.ps1"` 실행하여 서버 업로드·`index.html`·`versions.json` 자동 갱신(GitHub Releases 링크/커맨드 사용 금지).


### 🛠️ 도구 사용 실수 방지: `replace_file_content` 줄 번호 포함 금지
- **실제 실수**: `view_file`로 확인한 내용 앞의 줄 번호(`136: `, `150: ` 등)를 복사해 `TargetContent`나 `ReplacementContent`에 전달했다가 `chunk 0: target content not found` 에러를 반복 유발함.
- **방지 원칙**: 파일 수정 도구를 호출할 때는 파일의 **순수한 실제 코드(공백, 들여쓰기 포함, 줄 번호 절대 제외)**만을 정확하게 지정할 것.

### 🖥️ UI 컨트롤 라이프사이클 4단계 및 너비·줄바꿈·동적 리사이징 원칙 ('반쪽짜리 구현' 금지)
- **동적 레이아웃 및 리사이징 (WM_SIZE 처리)**:
  - `.rc` 파일에 정의된 컨트롤 크기 및 위치는 픽셀이 아닌 **DLU(Dialog Units)** 기반이므로, 시스템 DPI나 시스템 폰트에 따라 렌더링되는 크기가 달라집니다.
  - 따라서 `WM_SIZE` 핸들러에서 하드코딩된 픽셀 값(예: `width - 90`)을 사용한 위치/크기 계산을 피해야 합니다.
  - 항상 `GetWindowRect`로 컨트롤의 실제 렌더링 크기(width/height)를 구하거나, `MapDialogRect`를 통해 DLU를 픽셀로 변환한 후, 부모 클라이언트 영역(`GetClientRect`)에 비례하여 동적으로 배치(우측/하단 정렬 등)하세요.
- **UI 구현 4단계 완결**: 리소스 선언(`.rc`) ➡️ 컨트롤 초기화(`WM_INITDIALOG`) ➡️ 조작/렌더링(`WM_COMMAND`, `WM_DRAWITEM` 등) ➡️ 반응형 재배치(`WM_SIZE`).
- **1줄 라벨 줄바꿈 방지**: 1줄 라벨에는 반드시 `SS_LEFTNOWORDWRAP`을 사용하고, 한글 기준 글자당 최소 14~15px 이상의 넉넉한 너비를 할당할 것.
- **체크박스/라디오 너비 계산**: `텍스트 글자 폭 + 체크마크(24px) + 안전 마진(20~30%)`을 무조건 합산하여 할당할 것.
- **최소 창 크기 방어**: 반응형 대화상자는 `WM_GETMINMAXINFO`를 필수로 구현하여 사용자가 창을 줄이더라도 컨트롤이 겹치거나 깨지지 않도록 최소 너비/높이를 제한할 것.

### 🎨 깜빡임 없는 UI 업데이트 (In-place Update & Notification Suppression)
- 리스트뷰(`ListView`) 등의 아이템 상태가 일부 변경되었을 때, 전체 리스트를 지우고 새로고침(`DeleteAllItems` 후 재로드)하지 말 것.
- 화면 깜빡임과 스크롤 초기화를 방지하기 위해 `ListView_SetItemText` 등을 사용하여 **변경된 특정 행(Row)만 부분 업데이트(In-place Update)** 해야 함.
- 대량의 아이템 갱신 시 불리언 가드(`g_bUpdating = true`)와 `WM_SETREDRAW`를 걸어 `LVN_ITEMCHANGED` 연쇄 이벤트 폭주 및 화면 깜빡임을 원천 차단할 것.

### 🖌️ Win32 Dialog 내 Custom Draw 처리 (`DWLP_MSGRESULT`)
- DialogBox 기반의 윈도우(DialogProc)에서 `WM_NOTIFY` 메시지의 `NM_CUSTOMDRAW`를 처리할 때, 직접 return 값을 반환하면 시스템이 인식하지 못하고 무시하는 경우가 발생함.
- 반드시 `SetWindowLongPtr(hWnd, DWLP_MSGRESULT, 반환값)`을 호출하여 결과를 명시한 후, `return (INT_PTR)TRUE;`를 반환해야 정상적으로 렌더링을 가로채거나(`CDRF_NOTIFYPOSTPAINT`) 넘길 수 있음.
- 기존 컨트롤의 아이콘이나 체크박스 등을 보존하면서 텍스트만 다르게 그리고 싶다면, `CDRF_SKIPDEFAULT` 대신 `CDRF_NOTIFYPOSTPAINT`를 사용하여 기본 렌더링이 끝난 후 `CDDS_ITEMPOSTPAINT` 단계에서 덮어쓰는 방식을 사용해야 함.

### 🌲 TreeView 폴더 확장 시 Auto-Scroll(화면 튐) 방지
- `SysTreeView32` 컨트롤에서 사용자가 폴더(+)를 확장하여 다수의 자식 노드를 삽입(`TVN_ITEMEXPANDING`)할 때, 컨트롤이 자식들을 화면에 욱여넣으려고 자동 스크롤하면서 부모 노드가 화면 최상단으로 튕겨 올라가는 불쾌한 UX가 발생함.
- 이를 방지하기 위해 노드 삽입 직전 `GetScrollPos(hTree, SB_VERT)`로 스크롤 위치를 기억하고, `PostMessage` 등을 이용해 비동기로(즉시) 해당 스크롤 위치를 복구(`WM_VSCROLL`)하여 화면이 그 상태 그대로 유지되도록 처리해야 함.

### 🔤 C++ 트레일링 역슬래시(`\`) 줄바꿈(Line-Splicing) 버그 방지
- C/C++ 소스 및 헤더의 한 줄 주석(`//`) 끝에는 절대로 단독 역슬래시(`\`)를 두지 말고, `\\` 또는 `(예: C:\\)` 등으로 처리할 것. 전처리기가 다음 줄을 주석으로 삼키는 참사 방지.

### ⌨️ 사용자 입력 시나리오 검증 및 키보드 편의성 보장
- 표준 Edit 컨트롤을 사용하고 유연한 파서를 작성할 것. 마우스 클릭 또는 포커스 진입 시 `EM_SETSEL(0, -1)`을 보내 즉시 전체 선택 수정 모드를 제공하고, Enter 키 입력 시 대화상자가 닫히지 않도록 서브클래싱(`DLGC_WANTALLKEYS`)할 것.

### 🔒 멀티스레드 동기화 뮤텍스(Lock) 내부 동기식 디스크 I/O 배제
- 워커 스레드 동기화 임계 영역(Mutex Lock) 내부에서는 디스크/네트워크 시스템 콜을 일절 배제하고 **순수 RAM 메모리 해시셋/맵 조회 및 삽입(0.0001ms)**만 수행할 것. 이미 확인된 경로는 RAM 해시셋에 캐싱하여 중복 디스크 I/O를 0ms로 통과시킬 것.

### 🧵 백그라운드 워커 스레드의 COM 다중 스레드 아파트먼트 초기화
- Shell Property Store, WIC, IShellItem, WASAPI 등을 워커 스레드에서 사용할 때는 시작 시 `CoInitializeEx(NULL, COINIT_MULTITHREADED)`를, 종료 시 `CoUninitialize()`를 반드시 쌍으로 호출할 것.

### 🗑️ 데이터 유실 방지를 위한 파일 안전 삭제 원칙
- 파일 삭제 시 `SHFileOperationW` + `FOF_ALLOWUNDO`로 휴지통 복구 여지를 남길 것.

### 📜 PowerShell 텍스트 파일 조작 시 UTF-8 인코딩 강제
- Windows PowerShell에서 `Add-Content`나 `Out-File` 등의 명령어로 텍스트 파일에 내용을 덧붙이거나 작성할 때, 기본 인코딩(ANSI 등)이 적용되어 기존 UTF-8(특히 한글)이 깨지는 현상이 발생함.
- 따라서 파일 I/O를 수행하는 셸 스크립트를 작성할 때는 반드시 `-Encoding UTF8` 파라미터를 명시하여 인코딩 깨짐을 원천 차단할 것.

### 🖥️ Windows 배치 스크립트(.bat) 생성/수정 시 CP949(EUC-KR) 인코딩 강제
- **배경**: 한국어 Windows 명령 프롬프트(`cmd.exe`)는 기본 콘솔 인코딩으로 CP949(코드페이지 949)를 사용함.
- **철칙**: 배치 파일(`.bat`)에 한글 안내 메시지(`echo ...`)나 주석이 포함되는 경우, 일반 UTF-8로 저장하면 콘솔 실행 시 심각한 한글 깨짐(모지바케)이 발생하므로 반드시 한국어 Windows ANSI 규격인 **CP949(EUC-KR)**로 명시적으로 인코딩하여 저장할 것. (PowerShell 조작 시 `[System.Text.Encoding]::GetEncoding(949)` 또는 Python `encoding='cp949'` 사용)

---

# 2. 오디오 제어 및 volumecontrol 프로젝트 특화 규칙 (Project-Specific Traps)

본 프로젝트(볼륨 제어, Core Audio WASAPI, 투명 OSD 위젯, 드래그 앤 드롭 그리드) 도메인 특성상 반드시 준수해야 하는 규칙입니다.

### 🔍 데이터 수집 시 레지스트리 유연한 파싱 (Fallback 구현)
- Windows 레지스트리를 통해 프로그램 정보 등을 조회할 때, `InstallLocation` 같은 표준 키는 비어있거나 누락된 경우가 매우 많음.
- 항상 특정 키 값이 비어있을 것을 가정하고, `UninstallString`이나 `DisplayIcon` 같은 다른 문자열에서 `.exe` 경로와 디렉토리를 역추적해내는 **Fallback(예비) 로직**을 반드시 구현하여 데이터 수집의 정확도와 안정성을 높일 것.

### 🎨 투명 윈도우(`LWA_COLORKEY`)에서의 폰트 렌더링 최적화
- `LWA_COLORKEY`를 사용하여 배경을 투명하게 만드는 레이어드 윈도우(Layered Window)에 텍스트를 출력할 때, `CreateFont`의 파라미터로 `CLEARTYPE_QUALITY`를 사용하면 안 됨.
- ClearType의 서브픽셀 렌더링이 배경색과 혼합되면서 투명화 처리(Color Key)가 제대로 되지 않아 글씨 외곽이 번지거나 두껍게 나오는 현상(Color Fringing)이 발생함.
- 이 경우 반드시 `ANTIALIASED_QUALITY`를 사용하여 그레이스케일 안티앨리어싱을 적용함으로써 텍스트 렌더링 품질을 유지하고 투명화가 깔끔하게 되도록 해야 함.

### 🔊 Core Audio (WASAPI) 기본 출력 장치 변경 실시간 감지
- Windows에서 사용자가 기본 오디오 출력 장치를 변경(블루투스 이어폰 연결, 헤드셋 전환, 작업표시줄 사운드 출력 전환 등)하더라도, 기존에 획득한 `IAudioEndpointVolume` 인터페이스 포인터는 여전히 유효한 COM 객체로 남아 있어 함수 호출(예: `GetMasterVolumeLevelScalar`)이 정상(`S_OK`) 반환됨.
- 이 때문에 단순히 오류 발생 여부만 체크해서는 장치 변경을 알아채지 못하고 이전 장치의 볼륨만 계속 조절하는 문제가 발생함.
- 이를 해결하기 위해 `IMMNotificationClient`를 구현하여 `RegisterEndpointNotificationCallback`을 통해 `OnDefaultDeviceChanged` 콜백을 등록해야 함.
- 콜백은 백그라운드 RPC/MTA 스레드에서 호출되므로, `PostMessage`나 원자적 플래그(`InterlockedExchange`)를 통해 메인 UI(STA) 스레드로 안전하게 전달한 뒤 새 기본 엔드포인트(`IMMDevice::Activate`)로 볼륨 인터페이스를 재초기화(Re-initialize)해야 함.
- 또한 주기적 확인 루틴(`EnsureAudio`)에서 현재 기본 장치의 고유 ID(`IMMDevice::GetId`)를 저장된 장치 ID와 비교하는 Fallback 로직을 함께 구현하면 이벤트 누락 시에도 안전하게 복구됨.

### 🖱️ 커스텀 컨트롤을 활용한 2차원 직관적 드래그 앤 드롭 UI 구현
- 표준 Win32 리스트뷰(`SysListView32`)는 2열 이상의 그리드 형태나 실제 출력 영역을 직관적으로 미러링하는 배치 변경 및 실시간 미리보기를 제공하기에 시각적 제약과 깜빡임 문제가 있음.
- 실제 출력 형태(예: 4열 x 2행 위젯 등)와 동일한 배치를 갖는 커스텀 윈도우 클래스를 등록하고 더블 버퍼링(`CreateCompatibleDC` / `BitBlt`) 기반의 `WM_PAINT`와 드래그 앤 드롭 상태 머신(`WM_LBUTTONDOWN`, 이동 임계값 4px 체크 후 `SetCapture`, 드롭 타깃 피드백, `WM_LBUTTONUP`에서 `std::swap`)을 구현하면 외부 라이브러리 없이도 반응성이 뛰어나고 직관적인 사용자 경험(UX)을 완성할 수 있음.

### 🖥️ 고DPI 및 다중 모니터 환경에서의 폰트/창 비트맵 스트레칭 방지 (Per-Monitor V2 DPI & MulDiv 스케일링)
- 구형 API인 `SetProcessDPIAware()`는 프로세스를 단일 시스템 DPI에 고정시킴. 이로 인해 다중 모니터(배율 불일치), 절전 모드(Sleep) 복귀, 화면 해상도/배율 변경 시 Windows DWM이 창을 강제로 비트맵 확대/축소(Bitmap Stretching)하여 폰트가 저해상도 이미지처럼 뭉개지고 블러(Blur) 처리되는 현상이 간헐적으로 발생함.
- 반드시 런타임에 `SetProcessDpiAwarenessContext(DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2)`를 최우선 적용(실패 시 `SetProcessDpiAwareness` -> `SetProcessDPIAware` Fallback)하여 DWM 가상화 확대를 원천 차단해야 함.
- 또한 모든 폰트 높이(`CreateFontW`) 및 윈도우 배치 좌표/패딩은 `-MulDiv(기본픽셀, dpi, 96)`로 현재 모니터의 실제 DPI(`GetDpiForWindow`)에 비례하여 동적으로 계산하고, `WM_DPICHANGED`와 `WM_SETTINGCHANGE` / `WM_THEMECHANGED` 메시지를 핸들링하여 배율 및 테마 변화 시 레이아웃과 폰트를 즉시 갱신해야 함.

### 🪟 레이어드 윈도우(`WS_EX_LAYERED`) 마우스 클릭 투과 방지 및 팝업 메뉴 Z-Order/배제 영역 보장
- **레이어드 투명 영역 클릭 투과 버그 및 DWM 우회 한계**:
  - `LWA_COLORKEY`를 사용하는 레이어드 윈도우는 Windows DWM에 의해 컬러키 색상(투명 배경) 영역의 마우스 이벤트가 창(`SysMonitorWndProc`)으로 전달되지 않고 뒷 창(`Shell_TrayWnd`)으로 강제 통과(Bypass)됨.
  - 단순 `WM_NCHITTEST`에서 `HTCLIENT`를 반환하는 것만으로는 DWM의 투명 픽셀 마우스 바이패스를 막을 수 없어, 텍스트가 아닌 여백을 클릭하면 마우스 우클릭 메시지가 아예 들어오지 않는 버그가 발생함.
  - **해결 원칙**: 상시 동작하는 전역 저수준 마우스 훅(`WH_MOUSE_LL`, `LowLevelMouseProc`)에서 모니터링 창의 화면 사각형(`PtInRect(&rcMon, pt)`)을 검사하여, 모니터링 창 영역 내에서의 마우스 우클릭(`WM_RBUTTONDOWN`, `WM_RBUTTONUP`)을 선제적으로 가로채어(`return 1`) 작업표시줄로의 누수를 차단하고 메인 루프에 비동기 메시지(`WM_APP_SHOW_MONITOR_MENU`)를 전달하여 메뉴를 표출해야 함.
- **주기적 타이머에 의한 팝업 메뉴 가림 및 Z-Order 역전 방지**:
  - `UpdateSysMonitorLayout` 등에서 매초 `SetWindowPos(..., HWND_TOPMOST)`를 무조건 호출하면, 사용자가 띄운 팝업 메뉴(`#32768`) 위로 모니터링 창이 올라와 메뉴를 가려버리는 치명적인 버그가 발생함.
  - 메뉴가 열려 있는 동안 활성화되는 불리언 가드(`g_bMenuOpen = true`)를 적용하여 메뉴가 떠 있는 동안에는 타이머에 의한 Z-order 재배치 및 무효화를 스킵해야 함.
  - 또한 이전 좌표/크기와 비교하여 실제로 위치나 크기가 변경되었을 때만 `SetWindowPos`를 호출하도록 최적화해야 함.
- **메뉴 배제 영역 지정 (`TrackPopupMenuEx` + `TPMPARAMS.rcExclude`) 및 커서 좌표 충돌 방지**:
  - 팝업 메뉴 생성 시 `TrackPopupMenuEx`의 `TPMPARAMS.rcExclude`에 모니터링 창 RECT를 지정하면 메뉴가 모니터링 화면을 가리지 않음.
  - **주의**: 모니터링 창 내부를 클릭한 경우 마우스 좌표 `pt` 자체가 `rcExclude` 안에 위치하게 되므로, `TPM_BOTTOMALIGN`과 함께 쓰이면 Windows 내부 배제 배치 알고리즘과 충돌하여 메뉴가 즉시 닫히거나 표시되지 않는 문제가 발생함.
  - 반드시 모니터링 창 내부 클릭 시 `pt.y`를 모니터링 창 상단(`rcExclude.top`, 상단 작업표시줄은 `rcExclude.bottom`)으로 보정하여 메뉴 바닥이 창 외곽에 밀착되어 정갈하게 펼쳐지도록 좌표를 보정해야 함.
  - 또한 메뉴를 띄울 때 숨은 창이 아닌 실제로 눈에 보이는 최상위 윈도우(`g_hSysMonitorWnd`)를 Owner 및 `SetForegroundWindow` 대상으로 넘겨야 포그라운드 활성화가 실패하지 않고, 메뉴 윈도우 역시 최상위(`TOPMOST`) 계층으로 올바르게 생성됨.

### ⏱️ 종료 타이머 입력 라벨 순서 (숫자 뒤에 단위)
- **실제 실수**: 컴퓨터 종료 타이머 대화상자에서 단위 라벨을 입력칸 앞에 배치해 `시간: 0 분: 0 초: 0`으로 읽혔다. 사용자가 `00시 00분 00초` 순서여야 한다고 지적함 (2026-12-16).
- **방지 원칙**: 시간 입력 UI는 입력칸 뒤에 단위(시/분/초)를 붙이고, 초기값·포커스 해제 시 `%02d` 두 자리로 표시할 것.

### 🖱️ 모니터링 메뉴가 항상 같은 자리에 뜨는 문제 (화면 끝 클램프)
- **실제 실수**: 모니터링 창은 트레이 옆 화면 오른쪽에 있는데 메뉴를 `TPM_LEFTALIGN`으로 띄워서, 메뉴가 화면 오른쪽 끝에 걸릴 때마다 Windows가 메뉴를 왼쪽으로 밀어 고정된 자리에 뜨는 것처럼 보였다. 사용자가 우클릭 위치에서 떠야 한다고 지적함 (2026-12-16).
- **방지 원칙**: 팝업 메뉴는 클릭 좌표를 훅에서 그대로 전달받아 그 위치에 띄우고, 오른쪽 공간이 메뉴 너비(메뉴 폰트로 실측 + 여백)보다 좁으면 `TPM_RIGHTALIGN`으로 뒤집어 메뉴 끝이 클릭 위치에 오게 할 것.

### 🖱️ 떠 있는 메뉴를 다른 곳 우클릭으로 옮기기 (EndMenu + 재표시 예약)
- **실제 실수**: 메뉴가 떠 있는 상태에서 모니터링 화면 다른 곳을 우클릭해도 기존 메뉴가 그대로 유지됐다. 훅이 우클릭을 삼켜서 메뉴 모달 루프가 클릭을 못 보고, `WM_APP_SHOW_MONITOR_MENU`를 보내도 `g_bMenuOpen` 가드에 걸려 무시됐기 때문이다. 사용자가 다른 곳에 떠야 한다고 지적함 (2026-12-16).
- **방지 원칙**: 메뉴가 열려 있을 때의 우클릭은 새 좌표를 예약(`g_bMenuReopenPending`)하고 `EndMenu()`로 기존 메뉴를 닫은 뒤, `ShowTrayMenu` 루프가 예약 좌표에 다시 띄울 것. PostMessage만으로는 모달 루프 안에서 먼저 소비돼 가드에 걸릴 수 있다.

### 🪝 저수준 마우스 훅이 조용히 제거되는 문제 (워치독 재설치)
- **실제 실수**: 아침에 잘 되던 모니터링 우클릭이 몇 시간 뒤 반응이 없어졌다. Windows는 `WH_MOUSE_LL` 콜백이 시간 제한(LowLevelHooksTimeout)을 넘기면 훅을 아무 통보 없이 제거하는데, 한 번만 설치하고 방치해서 복구가 안 됐다 (2026-12-17 사용자 보고).
- **방지 원칙**: 저수준 훅은 설치로 끝내지 말고 타이머 워치독(10초)으로 주기적으로 `UnhookWindowsHookEx` 후 재설치할 것. 메뉴가 열려 있을 때는 건너뛴다.

### 🖱️ 모니터링 우클릭 메뉴가 다시 안 뜨는 문제 (메뉴 갇힘 방어)
- **실제 실수**: v2.7.4 훅 워치독을 넣은 뒤에도 모니터링 우클릭 메뉴가 안 떴다. 실측 결과 프로세스·모니터링 창(보임, 작업표시줄 위 rect 정상)은 살아 있었다. 메뉴가 보이지 않는 상태로 모달 루프에 갇히면 `g_bMenuOpen`이 계속 true라 이후 메뉴가 전부 무시되고, 워치독도 메뉴 열림 상태에서는 훅 재설치를 건너뛰어 복구가 안 됐다 (2026-12-19 사용자 보고).
- **방지 원칙**: 워치독은 메뉴 열림 여부와 무관하게 훅을 재설치하고, 120초 넘게 열린 메뉴는 `EndMenu()`로 강제 종료해 `g_bMenuOpen`을 풀 것. 메뉴 소유자는 레이어드 모니터링 창이 아니라 트레이 메뉴와 같은 메인 창으로 통일하고, 메뉴 표시/종료/무시를 로그로 남겨 다음 재현 때 원인을 확정할 것.

## 공통 규칙: 설치 완료 전 프로그램 실행 금지 (2026-12-31 사용자 지시)
- 설치 프로그램(Setup)은 설치가 완전히 끝난 뒤에만 프로그램을 실행한다. 파일 복사·바로가기·시작프로그램 등록·제거 정보 등록이 끝나기 전에 프로그램 창(설정 창 포함)이 뜨면 안 된다.
- 실행은 설치 완료 화면의 "프로그램 실행" 체크박스(기본 체크)를 켠 상태로 완료 버튼을 눌렀을 때만 한다.
- 업데이트 설치 경로도 같다: 설치가 완전히 끝난 뒤에만 프로그램을 재실행한다.
- 단일 인스턴스 앱은 설치 중 실행되면 설정 창을 띄울 수 있으므로, 설치 중 앱을 실행해 검증/등록하는 방식은 금지한다. 검증은 --selftest 같은 창 없는 모드로 한다.
- 이 규칙은 모든 프로그램 공통이다. (EasyCapture v1.0.0에서 설치 완료 전에 프로그램 창이 먼저 떠서 사용자가 지적함 — 반복되는 문제라 공통사항으로 기록)
- **easyinstall의 `--register`/`--unregister` 자동 호출은 기본 꺼짐(opt-in)이다 (2026-12-31 사용자 결정, easyinstall v1.0.12).** 파일 연결·셸 메뉴 등록이 필요한 프로그램만 패키징 시 `package_dist.ps1 -Register`(또는 easyinstall CLI `--register 1`, GUI 체크박스)로 켠다. opt-in 현황: clearMax·easypic·easyzip(파일 연결/셸 메뉴), easycapture(시작프로그램 경로 갱신/해제), easyplayer(--unregister 파일 연결 정리). 나머지는 호출하지 않는다. 그래도 프로그램 진입부에서 `--register`/`--unregister`를 창 없이 처리하는 무음 처리는 방어선으로 유지한다.

## UI 디자인: tailremote 패널 스타일 (2027-01-01 사용자 지시, v2.7.7 적용)
- 윈도우 프로그램 UI는 tailremote 패널 스타일로 한다: 배경 흰색 `#FFFFFF` (회색 배경 금지, 2027-01-01 사용자 지시; 카드는 테두리·그림자로 구분), 흰색 둥근 카드(반경 14, 테두리 `#E8EAEE`, 부드러운 그림자), 본문 `#181B21`, 보조 `#707681`, accent `#347CF3`, 주요 버튼 그라데이션 `#2D75F0`→`#3A82F6`, 선택 tint `#ECF3FF`, Segoe UI/맑은 고딕, 넉넉한 여백. 구버전 Win32 회색 다이얼로그(GroupBox·COLOR_BTNFACE 배경) 금지, 연보라 금지.
- VolumeControl 적용 범위(v2.7.7): 설정/종료 타이머 대화상자는 카드형(`PanelStyle` 헬퍼, `.rc` 좌표와 코드의 카드 DLU 사각형이 일치해야 함), 모니터링 항목 그리드는 tint 슬롯+둥근 모서리, 볼륨 오버레이는 흰 둥근 카드+파란 그라데이션 바(창 영역으로 모서리 클립). 작업표시줄 모니터링 오버레이는 작업표시줄 배경색(ColorKey) 유지가 필수라 글자색만 패널 팔레트로 맞춘다.
- 디자인 변경 시 기능 동작(특히 모니터링 우클릭 메뉴·훅 워치독·메뉴 위치 보정)은 건드리지 않는다.

### 볼륨 오버레이 깜빡임 (2027-01-01 사용자 실기 지적, v2.7.8 수정)
- **실제 실수**: v2.7.7에서 오버레이를 흰 둥근 카드로 바꾸면서 볼륨 조절 때마다 창이 깜빡였다. 원인은 세 가지가 겹친 것: (1) `ShowVolumeDisplay`가 매번 `PositionVolumeWindow`로 `SetWindowPos`+`SetWindowRgn(TRUE)`를 호출해 레이어드 창 전체 재그리기를 강제, (2) `InvalidateRect(..., TRUE)`로 배경을 먼저 지움, (3) `WM_PAINT`가 화면 DC에 직접 그려 중간 단계가 그대로 보임. 검은 배경 시절에는 지우기 색과 배경이 같아 안 보였을 뿐이다.
- **방지 원칙**: 오버레이는 (a) 위치·크기·영역이 실제로 바뀔 때만 `SetWindowPos`/`SetWindowRgn`, (b) 이미 보이면 `ShowWindow` 생략, (c) `InvalidateRect(..., FALSE)` + `WM_ERASEBKGND`에서 1 반환, (d) `WM_PAINT`는 메모리 DC 더블 버퍼링 후 한 번의 `BitBlt`로 복사할 것.
