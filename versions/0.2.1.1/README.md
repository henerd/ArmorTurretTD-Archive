# Armor Turret TD 0.2.1.1

2026-12-28 · 리메이크 · 본편 태그 `v0.2.1.1` · [정식 배포](https://github.com/henerd/ArmorTurretTD-Archive/releases/tag/0.2.1.1)

## 먼저 전장을 고르세요

- **게임 시작**을 누르면 7개 전장이 표시됩니다. 경로와 설치 가능 칸을 확인하고 사각형 또는 육각형 격자를 선택하세요. 처음에는 5웨이브 **신속 방어**를 추천합니다.
- **게임 종료**를 누르면 한 번 더 묻습니다. Esc와 Android 뒤로가기는 열린 메뉴, 배치나 선택을 먼저 취소합니다. PC에서 창을 닫을 때도 종료를 확인합니다.
- 확인창에서는 전투가 잠시 멈춥니다. **취소**를 누르면 고른 전장과 격자, 전투와 일시정지 상태가 유지됩니다. 종료를 확정하면 전투 중간부터 이어 할 수 없습니다.

## 기존 플레이어

진행 중인 전투를 마치고 앱을 다시 열거나 **다시 확인**을 누르세요. **v0.2.1.1**로 갱신되면 **게임 시작**부터 변경 사항이 적용됩니다. 업데이트를 확인하는 런처 자체에서도 종료 확인을 쓰려면 새 설치 파일을 사용하세요.

## 설치

[Windows ZIP](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.2.1.1/ArmorTurretTD_0.2.1.1_Windows.zip) · [Android APK](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.2.1.1/ArmorTurretTD_0.2.1.1_Android.apk) · [Web ZIP](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.2.1.1/ArmorTurretTD_0.2.1.1_Web.zip)

- Windows는 ZIP을 풀어 `ArmorTurretTD.exe`를 실행하세요. Android는 ARM64 또는 x86_64에서 APK를 설치하세요. 두 PCK는 런처가 자동으로 받습니다.
- Android APK는 기존 테스트 키로 서명했습니다. 같은 서명의 원본 0.3.0-alpha가 설치되어 있으면 해당 앱을 교체합니다. 원본 저장 기록의 호환은 확인되지 않았습니다. 이전 리메이크 0.1.1.0과는 앱 ID가 다릅니다.
- Web ZIP은 압축을 풀어 로컬 HTTP 서버에서 `index.html`을 여세요.
- [게임 소스](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.2.1.1/ArmorTurretTD_0.2.1.1_source.zip)는 본편 태그 `v0.2.1.1` 기준입니다. 파일별 SHA-256은 [검증 목록](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.2.1.1/SHA256SUMS.txt)에서 확인할 수 있습니다.

## 검증

Godot 4.7.1로 빌드했습니다. 무음 회귀 시험 14종을 통과했고 Windows, Android 에뮬레이터, Web에서 전장 선택 화면과 종료 확인창을 검증했습니다. Android 버전 코드는 20101입니다.

![Android 런처](launcher.png)

![전장 선택](screenshot.png)

![종료 확인](confirm.png)

## 배포 파일 검증 정보

| 파일 | 크기 (B) | SHA-256 |
|---|---:|---|
| ArmorTurretTD_0.2.1.1_source.zip | 10799898 | EA9D472EA028D990F0A3520DE3AB49DC0BC14212E63F9474259A138666D478B8 |
| ArmorTurretTD_0.2.1.1_Windows.zip | 49516150 | 83429659BF102B18EE27D95D742A8A0ED9B612B58A535CE6C74EC9F04DE14BA8 |
| ArmorTurretTD_0.2.1.1_Web.zip | 17365687 | D3E2086F22CC8F18D97C225CA92E07014E620BC2982466B6DC421341EF0BAE2D |
| ArmorTurretTD_0.2.1.1_Android.apk | 64135269 | 40C03247DBAD1829B34319DDB2B878896BB900D32B8ED876FEF45D7A79E27CAB |
| ArmorTurretTD-Windows.pck | 11656768 | B588DE11265C7BD0FD67E659D08A91C0AE42FCC180CD4C0A1A31D441F18427E8 |
| ArmorTurretTD-Android.pck | 11656768 | B588DE11265C7BD0FD67E659D08A91C0AE42FCC180CD4C0A1A31D441F18427E8 |
| SHA256SUMS.txt | 579 | CADF736087E55B78845CE966759DC578BE1B664CF49230FEE27FE1C8F2C8030E |
