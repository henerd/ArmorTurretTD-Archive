# Armor Turret TD 0.5.0.0

2026-12-30 · 리메이크 · 본편 태그 `v0.5.0.0` · [정식 배포](https://github.com/henerd/ArmorTurretTD-Archive/releases/tag/0.5.0.0)

GEMINI 122mm 쌍열포가 추가됐습니다. 두 포신이 동시에 발사되고, 강제 냉각을 마치면 표적 탐색과 양쪽 장전이 함께 시작됩니다.

- Lv.2부터 HEAT를 사용할 수 있습니다. 일제사격 한 번에 AP는 150, HEAT는 330이 듭니다.
- GEMINI와 HOUND에 강화 냉각기를 장착하면 강제 냉각 시간이 20% 줄어듭니다.
- Windows 런처의 최신 버전 조회와 Android 첫 실행 안정성을 개선했습니다.

기존 런처는 업데이트 확인 후 게임을 시작하면 됩니다. 런처 자체의 수정도 적용하려면 Windows ZIP의 실행 파일을 교체하거나 Android APK를 기존 앱 위에 설치해 주세요.

## 검증

Godot 4.7.1로 빌드했습니다. 무음 회귀 시험 22종을 통과했고 Windows, Android 에뮬레이터, Web에서 전장 선택 화면과 종료 확인창을 검증했습니다. Android 버전 코드는 50000입니다.

![Android 런처](launcher.png)

![전장 선택](screenshot.png)

![종료 확인](confirm.png)

## 배포 파일 검증 정보

| 파일 | 크기 (B) | SHA-256 |
|---|---:|---|
| ArmorTurretTD_0.5.0.0_source.zip | 22953636 | FCF83EAB5CAC9478ADE84DF57EEE0AD0F9AFAA44441DF560D7AE17DDECC4FEB9 |
| ArmorTurretTD_0.5.0.0_Windows.zip | 53450326 | 5ABEE55B88009284067F5B8502ED8AB62CD04C43E8B3D73B7DFA104BCB5821C9 |
| ArmorTurretTD_0.5.0.0_Web.zip | 21299457 | C4F957A3A1D984E63E79768DDBFC5E4D206F5FC8B58F11577154A0FD0DC05A26 |
| ArmorTurretTD_0.5.0.0_Android.apk | 68197115 | 2AC8F161846D3F1353374F61F5435707858E433863EA3F8DC7442C7C1EDEEC70 |
| ArmorTurretTD-Windows.pck | 15697424 | 00E70EF11125D9CD4866A4945979DED3C0BB5CE1379CAC81DCF084635723CEC5 |
| ArmorTurretTD-Android.pck | 15697424 | 00E70EF11125D9CD4866A4945979DED3C0BB5CE1379CAC81DCF084635723CEC5 |
| SHA256SUMS.txt | 579 | AAE4878CE5DCFD9CA9157FE6A900528109A89135FACEA9968AC1FBC3194B91C1 |
