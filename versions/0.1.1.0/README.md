# Armor Turret TD 0.1.1.0 — 사운드·배치 판정 업데이트

- 계보: 리메이크 (`A.B.C.D`) / C 업데이트 (기능 추가·수정)
- 날짜: 2026-12-24 / 본편 태그: `v0.1.1.0`

## 추가·변경
- 자체 합성 SFX 20종(`tools/generate_sfx.py`, 외부 샘플 없음): 포성(WASP 쌍열 / RANGER AP·HE), 착탄(AP 관통·부분 관통·도탄·HE 폭발), 장전, 적 엔진 루프(JACKAL·KESTREL), 적 격파, 건설·업그레이드·회수, 웨이브 시작, 기지 돌파 경보, 승리·패배, UI 클릭
- `SoundBank` 오토로드: one-shot 20채널 풀, 사운드별 쿨다운·피치 랜덤, 적별 엔진 루프(일시정지/속도 연동, 격파·돌파·리셋 시 정리)
- 타워 비겹침 강화: 최대 레벨 지지대 반경(WASP 34px, RANGER 44px) 기준 최소 간격·도로 이격·필드 경계·선택 반경 통일
- 맵 3D 전환은 이미지 입력 복구 후 진행 예정(0.2.0.0 후보)

## 다시 플레이하기
- **Android**: `ArmorTurretTD_0.1.1.0_Android.apk` (패키지 `com.henerd.armorturrettd.remake`, versionCode 10100, 테스트 서명, 기존 0.1.0.0 앱 위에 업데이트 설치 가능)
- **Windows**: `ArmorTurretTD_0.1.1.0_Windows.zip` 해제 후 `ArmorTurretTD.exe` 실행
- **Web**: `ArmorTurretTD_0.1.1.0_Web.zip` 해제 후 로컬 HTTP 서버로 `index.html`
- **소스**: `ArmorTurretTD_0.1.1.0_source.zip` (`v0.1.1.0` 스냅샷)

## 검증
- `test_placement.gd`: 동일 위치·근접 RANGER·도로 위 배치 모두 차단, 정상 배치·Lv3 업그레이드 성공
- `test_audio.gd`: 필수 사운드 이벤트 모두 발생(missing=[]), 엔진 루프 2대→리셋 0
- `test_playthrough.gd`: victory(46킬) / `test_economy.gd`: victory(생명 19, 45킬, 자원 542, 타워 4기)
- Windows exe headless exit 0, Android APK v2/v3 서명 검증

## 아카이브 자산 (SHA-256)
| 파일 | 크기 (B) | SHA-256 |
|---|---|---|
| ArmorTurretTD_0.1.1.0_source.zip | 7441373 | 72529726D0589DA8C6E8A19306EA934C171E838E9AF68EC2D6C4FF8A77664ABB |
| ArmorTurretTD_0.1.1.0_Windows.zip | 45138007 | 8AAD0A953EF12780362137E6DDE3669818548688900CCCC4472B4685CF14CA28 |
| ArmorTurretTD_0.1.1.0_Web.zip | 16313561 | A0B408475E4A5386F4313ECBA5EA5C7794AA52BAEABA4A123874AA6F9B562650 |
| ArmorTurretTD_0.1.1.0_Android.apk | 58411394 | 83A6F7EA87456CCCC469D30AC12F31BFE4CAC7D7C063E958A15C0CF553005B00 |

![0.1.1.0 전투 화면](screenshot.png)
