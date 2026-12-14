# 캐서린 클래식 한글패치

Catherine Classic 비공식 한글패치입니다.

**대상:** Steam판 Catherine Classic (`Catherine.exe` 2019-07 빌드, SHA-256 `ab4801d2…d7dc`)

스토리 대사·메일·층계참 대화 등 12,334개 문구와 메뉴·UI 1,965개, 실행 파일 속 화면 문자열 534건을 한국어로 바꿉니다. 글자가 들어간 이미지 412장(DDS·SP2)도 한글로 다시 그렸고, 게임 글꼴 2종에 Noto Sans KR 한글을 합쳤습니다.

## 받기

- [Catherine-Classic-Korean-Patch-v1.0.zip](https://github.com/m4k2g1p9-coder/catherine-classic-korean-patch/releases/download/v1.0/Catherine-Classic-Korean-Patch-v1.0.zip)

[Releases](https://github.com/m4k2g1p9-coder/catherine-classic-korean-patch/releases)에서도 받을 수 있습니다.

## 설치

1. 게임을 완전히 종료합니다.
2. ZIP을 새 폴더에 모두 풉니다. 안에 든 `data.zip`은 풀지 않습니다.
3. `설치.cmd`를 실행합니다. Steam 라이브러리에서 게임 폴더를 자동으로 찾고, 못 찾으면 경로를 묻습니다.
4. 게임 언어 설정은 그대로 둡니다. 일본어 음성으로 바꿔도 자막은 같은 한국어로 나옵니다.

되돌리려면 `원상복구.cmd`를 실행합니다. Steam 업데이트 전에는 먼저 원상복구하세요. 게임 버전이 달라 설치가 멈추면 패치도 새 버전이 필요합니다.

## 알려진 제한

- PC 설정 화면 문구는 Windows 시스템 로캘이 한국어(코드페이지 949)일 때만 한글로 나옵니다.
- 라푼젤 미니게임의 비트맵 글자, 키·패드 버튼 이름, 일부 설정 라벨(Yes/No, Left/Right, Normal, Fullscreen), 로고, 효과와 합쳐진 일부 이미지 글자(NOW LOADING, TIME, STEP 등)는 영어로 남습니다.

## 설치기 구조

ZIP에는 게임 데이터가 들어 있지 않습니다. `data.zip`에는 바뀌는 파일마다 원본 대비 차분(B4K1 형식)과 SHA-256 목록(`manifest.json`)만 있습니다.

- `patch.ps1 -Mode Install`: 원본 SHA-256을 확인하고 임시 파일로 한글 파일을 만든 뒤, 해시가 맞을 때만 원본을 `_ko_patch_backup`에 보관하고 교체합니다. 버전이 다른 파일이 하나라도 있으면 아무것도 바꾸지 않습니다.
- `patch.ps1 -Mode Restore`: 백업을 되돌리고 패치가 추가한 파일만 지웁니다.
- `patch.ps1 -Mode Check`: 상태만 보여 줍니다.
- `tools/kpkg.py`: 원본 폴더와 패치 결과 폴더에서 `data.zip`을 만드는 도구입니다.

설치기는 Windows 기본 PowerShell 5.1만 사용합니다.

## 라이선스

한글 글꼴은 Noto 글꼴(SIL Open Font License 1.1)을 씁니다. 비공식 팬 번역이며, 원작의 모든 권리는 원 저작권자에게 있습니다.

오류는 [Issues](https://github.com/m4k2g1p9-coder/catherine-classic-korean-patch/issues)로 알려 주세요.
