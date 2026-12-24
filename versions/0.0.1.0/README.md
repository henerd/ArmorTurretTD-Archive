# Armor Turret TD 0.0.1.0 — 리메이크 기반 구축

- 계보: 리메이크 (신규 `A.B.C.D` 계보 시작)
- 날짜: 2026-12-24
- 상태: 개발 기준선 (플레이어블 전투 콘텐츠는 0.1.0.0부터)
- 본편 태그: `v0.0.1.0`

## 내용
- 레거시(v0.2/v0.3)를 `legacy` 브랜치·`legacy-v0.3.0-alpha` 태그로 동결
- 새 Godot 4.7.1 프로젝트 기준선과 메인 허브 화면
- `VERSION` 단일 소스 + `tools/version.py` 동기화(project.godot, GDScript, export 프리셋)
- 새 UI 방향: 다크 글래스 전술 HUD, 모바일 가로 레이아웃, 계열별 식별색 6종 카드
- 고정 지지대 / 회전 헤드 분리 계약을 엠블럼과 카드 글리프로 시각화
- 버전 아카이브 저장소(`ArmorTurretTD-Archive`)와 정책 수립

## 다시 플레이하기
- **Web**: `ArmorTurretTD_0.0.1.0_Web.zip`을 풀고 로컬 HTTP 서버로 `index.html` 실행. 아카이브 Pages가 활성화되면 `https://henerd.github.io/ArmorTurretTD-Archive/play/0.0.1.0/`에서도 실행.
- **Windows**: `ArmorTurretTD_0.0.1.0_Windows.zip`을 완전히 풀고 `ArmorTurretTD.exe` 실행.
- **소스**: `ArmorTurretTD_0.0.1.0_source.zip`은 `v0.0.1.0` 태그 스냅샷. Godot 4.7.1로 열어 실행한다.

## 아카이브 자산 (SHA-256)
| 파일 | 크기 (B) | SHA-256 |
|---|---|---|
| ArmorTurretTD_0.0.1.0_source.zip | 21494 | CE4054BA10DA73BC9E632E98AC4DA1B37A1945905DFDF144A658EA51162E1B05 |
| ArmorTurretTD_0.0.1.0_Windows.zip | 39255389 | F449CBE5FB9AE9F6E0CA8A5070D6DDAE2CD0D189B5A4D339BCA42244BA103F69 |
| ArmorTurretTD_0.0.1.0_Web.zip | 10430971 | 746044191351EE63F1BF14B6A255017D916F12F6FFF8F294D1AA526F28E18AB2 |

![0.0.1.0 허브 화면](screenshot.png)
