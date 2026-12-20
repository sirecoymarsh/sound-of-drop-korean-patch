# 물방울의 소리 - 독에 잠기다 - 한국어 통합 패치

aiueoKompany(현 LYCORIS) / Sekai Project의 Windows Steam 게임 **《Sound of Drop - fall into poison - (しずくのおと)》** 비공식 한국어 통합 패치입니다. 정품 원본 게임이 설치되어 있어야 적용할 수 있으며, 본 저장소에는 원본 게임 파일이 포함되지 않습니다.

## 다운로드

- **릴리즈 페이지**: https://github.com/sirecoymarsh/sound-of-drop-korean-patch/releases
- 위 릴리즈 페이지에서 최신 차분 패치 압축파일(`xdelta` 통합판)을 내려받아 적용하세요.

## 한국어화 수록 내역

- **일본어 원문 기반 시나리오·UI 완역**: 시나리오 대사·지문·분기 문장 **7,991행**(선택 화면 44곳·선택지 99곳)과 시스템·장 제목·이름표 **459개** 한국어화
- **CG·배경·로고·UI 그래픽 177종 클린플레이트 식질**: 이벤트 CG 4종 및 썸네일 2종, 역·수족관·바·기념품점 배경 간판·소품 18종, 제작사 로고·주의문·타이틀 로고, 우클릭 수족관 지도 카드 28종, 정규 엔딩 4종·배드 엔딩 27종 카드, 애니메이션 `배드 엔딩` 텍스트, 메뉴 버튼 일체
- **오프닝(OP) 1편 & 엔딩(ED) 3편 영상 식질·이중 자막**: `OP.mkv`, `ED_good.mkv`, `ED_true.mkv`, `ED_another.mkv`에 Steam 공식 OST 가사 내지 기반 **일본어·한국어 이중 가사 자막**, 인물 7인 한국어 표기·타이틀 로고, **스태프 크레딧 167항목** 조판(원본 압축 음원 패킷 손실 없음)
- **한국어판 네이티브 편의 기능 (`sound_drop_tools.rpy`)**: 환경 설정 하단 툴바(`전체 개방`/`개방 취소`, 백업·병합 지원 `초기화`/`초기화 취소`, 7,991행 `문장 찾기` 및 일본어 원문 대조 `실시간 대사 편집`·`수정 이력`·`번역본으로 되돌리기`)
- **엔진 오류 수정 및 실기 완주 검증**: 2회차 `S-1` 도입부 `5% 할인` 대사의 구형 Ren'Py 퍼센트 서식 강제 종료 오류 수정, 정규 엔딩 4종 + 배드 엔딩 27종(총 31종) 및 영상 4편 실기 완주 확인

## 설치 방법

1. 게임을 종료하고 릴리즈 페이지에서 내려받은 최신 패치 ZIP을 `shizuku.exe`가 있는 게임 폴더에 통째로 압축 해제합니다.
2. **`apply-ko.bat`**을 실행합니다. `“한국어 패치를 적용했습니다.”` 문구가 표시되면 아무 키나 눌러 창을 닫고 평소처럼 게임을 실행하세요.
3. Windows의 PC 보호(SmartScreen) 창이 나타나면 `추가 정보` → `실행`을 선택해 주세요.

- 확인된 기존 제미니 시나리오 단독판이 설치되어 있으면 적용 과정에서 기존 파일을 게임 폴더의 `sound-drop-gemini-backup`에 자동으로 백업합니다.
- 한국어 Windows에서 게임 폴더 경로에 `来`·`暁` 같은 일부 일본식 한자가 포함되어 있으면 원본 게임(`shizuku.exe`) 시작 단계에서 오류가 날 수 있으므로 일반 Steam 기본 경로에서 적용해 주세요.

## 패치 제거 및 원복 방법

- 게임 폴더에서 `game/sound_drop_ko.rpa`, `game/sd_korean_tools.py`, `game/sound_drop_korean.rpy`, `game/sound_drop_tools.rpy`(및 대응하는 `.rpyc`), `game/tl/korean/` 안의 `system.rpy`, `system.rpyc`, `sd_choices.json`, `sd_gemini.json`을 삭제하면 순정 상태로 돌아갑니다(`apply-ko.bat`, `patch-data` 폴더도 삭제 가능).
- 원본 `game/archive.rpa`와 기존 저장 슬롯은 변경되지 않으며 그대로 보존됩니다.

## 대상 원본 파일 (Windows Steam판)

차분 패치는 아래 Steam 정식판(App `383460`, 빌드 `3411294`) 원본 `game/archive.rpa`를 기준으로 한국어 아카이브(`game/sound_drop_ko.rpa`)를 생성합니다.

| 파일 | 크기 (바이트) | SHA-256 |
| :--- | ---: | :--- |
| `game/archive.rpa` | `1,208,644,099` | `cfcad954dbd0280810281c14815e6c8b315ba7aca6295f7f401da56fac1382a3` |

## 크레딧 및 라이선스 안내

- 원작: **aiueoKompany (현 LYCORIS)** / 해외 배급: **Sekai Project**
- 본 패치는 정품 이용자의 편의를 위한 비공식 팬 한국어화 차분 패치입니다.
- 차분 적용 도구: `xdelta3 3.2.2` (Joshua MacDonald · Apache License 2.0, 패치 내 `patch-data/xdelta-LICENSE.txt` 동봉)
