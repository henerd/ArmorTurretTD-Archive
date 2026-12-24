# Armor Turret TD 0.1.0.0 — 첫 플레이어블 버티컬 슬라이스

- 계보: 리메이크 (`A.B.C.D`)
- 날짜: 2026-12-24
- 본편 태그: `v0.1.0.0`
- 상태: 플레이어블 프로토타입

## 내용
- 전장 1개(`작전 01 · 국경 전초기지`), 웨이브 5개
- 타워 2계열×3레벨: WASP(30mm 쌍열 연사), RANGER(105mm 단발, AP/HE)
- 적 2종: JACKAL(8×8 장갑차), KESTREL(현대 MBT)
- 정면·측면·후면 장갑 판정, AP 관통/부분 관통/도탄, HE 범위 피해
- **고정 지지대 + 회전 헤드 분리** (지지대는 회전하지 않음)
- 탭→탭 배치, 업그레이드, 탄종 전환, 회수(70%), 속도 1×/2×/3×, 일시정지, 결과 화면
- Blender 오프라인 32방향 아틀라스 + ambientCG CC0 `PaintedMetal004` 파생 재질
- Windows / Web / Android(arm64-v8a, x86_64) 빌드

## 다시 플레이하기
- **Android**: `ArmorTurretTD_0.1.0.0_Android.apk` 설치 (패키지 `com.henerd.armorturrettd.remake`, 레거시 앱과 공존, 최소 Android 7.0, 테스트 서명)
- **Windows**: `ArmorTurretTD_0.1.0.0_Windows.zip`을 완전히 풀고 `ArmorTurretTD.exe` 실행
- **Web**: `ArmorTurretTD_0.1.0.0_Web.zip`을 풀고 로컬 HTTP 서버(예: `python -m http.server 8080`)로 `index.html` 실행
- **소스**: `ArmorTurretTD_0.1.0.0_source.zip`은 `v0.1.0.0` 태그 스냅샷. Godot 4.7.1로 열어 실행

## 조작 (가로 고정 모바일 우선)
- 하단 포탑 카드 탭 → 전장의 빈 땅 탭: 배치
- 설치된 포탑 탭: 선택 → 오른쪽 패널에서 업그레이드·탄종·회수
- 상단 우측: 웨이브 시작·속도·일시정지, ESC: 취소/해제

## 아카이브 자산 (SHA-256)
| 파일 | 크기 (B) | SHA-256 |
|---|---|---|
| ArmorTurretTD_0.1.0.0_source.zip | 6257987 | BC539CC5EF8F592D0E65C05386EE371EF30FF3AFA12908F7216EB233046DC518 |
| ArmorTurretTD_0.1.0.0_Windows.zip | 44910880 | 2E372F808692E9AC573DBDFF5A5E0744FCFBCB310567959C1A21C64AB5988673 |
| ArmorTurretTD_0.1.0.0_Web.zip | 16086351 | 58AF2790FD5FF5A1EDE8CE1D1357E3446DE9984510A4A15EAE5AF79114D8D956 |
| ArmorTurretTD_0.1.0.0_Android.apk | 58165225 | D96A1827E30F5FC1549E8FA3ABB0EEDAEC54EED77EC86AC737AB1B667E461870 |

![0.1.0.0 교전 화면](screenshot.png)
![0.1.0.0 결과 화면](screenshot_result.png)

## 검증 메모
- 자동 완주: 5웨이브 46기 격파 victory
- 정상 경제(자원 680, 빌드 오더): victory, 생명 20, 자원 564, 타워 4기
- Android 에뮬레이터(Pixel 3a API 33, 호스트 RTX GPU): 설치·실행·터치 카드 탭→맵 탭 배치·웨이브 시작 확인, Godot 에러 없음
- Windows exe `--headless --quit-after` exit 0, APK v2/v3 서명 검증
