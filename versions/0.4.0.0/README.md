# Armor Turret TD 0.4.0.0

2026-12-30 · 리메이크 · 본편 태그 `v0.4.0.0` · [정식 배포](https://github.com/henerd/ArmorTurretTD-Archive/releases/tag/0.4.0.0)

## 처음 플레이할 때

- Windows는 Windows.zip을 풀고 ArmorTurretTD.exe를 실행하세요. Android는 Android.apk를 설치하세요.
- 기존 네이티브 런처는 실행할 때 새 버전을 확인하고 필요한 게임 팩을 받습니다. 런처에 **v0.4.0.0**이 표시되면 **게임 시작**을 누르세요. 기존 앱을 지울 필요가 없습니다.

## 이번 버전에서 달라진 점

- **무한 모드 · 청솔 고개**에서 보급기지에 투자하고 자동으로 이어지는 웨이브에 도전하세요. 포탑을 공격력 또는 연사력에 특화할 수 있습니다. 러시 모드와 무한 모드의 저장 공간은 분리됩니다.
- **러시 모드**에 기존 7개 전장과 65웨이브가 있습니다. 처음이라면 신속 방어로 시작해 보세요.
- **멀티슬롯**이 기본 배치 방식입니다. WASP는 2×2칸, SIEGE는 6×6칸을 차지합니다. 포탑별로 점유 모양이 다르고, 철원 포위로는 가로와 세로가 각각 10% 넓어집니다. 기존 4m 사각형과 육각형도 선택할 수 있습니다.
- **포탑링**에서 잔탄과 다음 발사 시점을 확인하세요. 전체 재장전과 HOUND 과열은 선택을 풀어도 표시됩니다. 설정에서 포신과 겹친 부분의 투명도를 바꿀 수 있습니다.

기존 사각형·육각형 저장은 **불러오기**에서 원래 격자로 이어집니다. 새 배치를 체험하려면 전장 선택 화면에서 **멀티슬롯**으로 새 전투를 시작하세요. 기존 전투를 남기려면 준비 단계에 수동 저장해 두세요.

## 검증

Godot 4.7.1로 빌드했습니다. 무음 회귀 시험 20종을 통과했고 Windows, Android 에뮬레이터, Web에서 전장 선택 화면과 종료 확인창을 검증했습니다. Android 버전 코드는 40000입니다.

![Android 런처](launcher.png)

![전장 선택](screenshot.png)

![종료 확인](confirm.png)

## 배포 파일 검증 정보

| 파일 | 크기 (B) | SHA-256 |
|---|---:|---|
| ArmorTurretTD_0.4.0.0_source.zip | 11260708 | 11C288BE40B1851CA22290E4204F5D6A77758429FDE23E8172B5AAD65E8A4407 |
| ArmorTurretTD_0.4.0.0_Windows.zip | 50133476 | 68034157C447AE674B2FCD781FDA56DE8F5336024E5221DC4A1764A561C3612A |
| ArmorTurretTD_0.4.0.0_Web.zip | 17983414 | 0B2077B3E31B71A787511F0373198E3E0B28679B19F5E08540CBA7EEE9AAEA94 |
| ArmorTurretTD_0.4.0.0_Android.apk | 64786279 | FC866BEA2620158E40301C053EDAC1FE2B54BF11917CAF6F6B52EDC8CD24FB52 |
| ArmorTurretTD-Windows.pck | 12299940 | F722CEE97B5A8FCAD6FFFF0EEFE4530E0820068EA250712ECFCFCD06010F021B |
| ArmorTurretTD-Android.pck | 12299940 | F722CEE97B5A8FCAD6FFFF0EEFE4530E0820068EA250712ECFCFCD06010F021B |
| SHA256SUMS.txt | 579 | E19278AAAE446F5DDF432D6B04764D263682D07ED057FF9275A2F729757B80CF |
