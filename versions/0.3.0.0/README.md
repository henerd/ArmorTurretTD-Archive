# Armor Turret TD 0.3.0.0

2026-12-28 · 리메이크 · 본편 태그 `v0.3.0.0` · [정식 배포](https://github.com/henerd/ArmorTurretTD-Archive/releases/tag/0.3.0.0)

## IBIS 박격포가 합류했습니다

- IBIS는 12~26m 떨어진 적에게 고폭탄을 곡사로 발사합니다. 빨간 원 안쪽에는 쏠 수 없으니 설계도를 놓을 때 최소 사거리를 확인하세요.
- 직격한 적은 2.5초 동안 느려집니다. 폭발 범위에만 닿은 적은 느려지지 않고, 감속 중 다시 맞아도 시간이 늘어나지 않습니다.
- 포탑 목록에 숨은 카드가 있으면 해당 방향에 화살표와 회색 그라데이션이 표시됩니다. 버튼이나 가로 쓸기로 이동하세요. 상단 홈으로 시점을 초기화하고 두 손가락이나 마우스 휠로 확대할 수 있습니다.

## 기존 플레이어

전투를 끝내고 런처를 다시 열거나 **다시 확인**을 누르세요. **v0.3.0.0**이 표시되면 **게임 시작**을 누르세요. 런처 자체의 터치 영역 개선은 새 설치 파일에 포함됩니다.

## 설치

[Windows ZIP](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.3.0.0/ArmorTurretTD_0.3.0.0_Windows.zip) · [Android APK](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.3.0.0/ArmorTurretTD_0.3.0.0_Android.apk) · [Web ZIP](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.3.0.0/ArmorTurretTD_0.3.0.0_Web.zip)

- Windows는 ZIP을 풀어 `ArmorTurretTD.exe`를 실행하세요. Android는 ARM64 또는 x86_64에서 APK를 설치하세요. 두 PCK는 런처가 자동으로 받습니다.
- Android APK는 기존 테스트 키로 서명했습니다. 같은 서명의 원본 0.3.0-alpha가 설치되어 있으면 해당 앱을 교체합니다. 원본 저장 기록의 호환은 확인되지 않았습니다. 이전 리메이크 0.1.1.0과는 앱 ID가 다릅니다.
- Web ZIP은 압축을 풀어 로컬 HTTP 서버에서 `index.html`을 여세요.
- [게임 소스](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.3.0.0/ArmorTurretTD_0.3.0.0_source.zip)는 본편 태그 `v0.3.0.0` 기준입니다. 파일별 SHA-256은 [검증 목록](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.3.0.0/SHA256SUMS.txt)에서 확인할 수 있습니다.

## 검증

Godot 4.7.1로 빌드했습니다. 무음 회귀 시험 17종을 통과했고 Windows, Android 에뮬레이터, Web에서 전장 선택 화면과 종료 확인창을 검증했습니다. Android 버전 코드는 30000입니다.

![Android 런처](launcher.png)

![전장 선택](screenshot.png)

![종료 확인](confirm.png)

## 배포 파일 검증 정보

| 파일 | 크기 (B) | SHA-256 |
|---|---:|---|
| ArmorTurretTD_0.3.0.0_source.zip | 11160357 | 88D10BC610972CD340F246AAD9F64546C75EB396D445A3FA379741CE6B827366 |
| ArmorTurretTD_0.3.0.0_Windows.zip | 50124782 | E0119B15E15A0D0741BCDEBE32F386B242D5B5525CF0DCCEB0E60CA351893612 |
| ArmorTurretTD_0.3.0.0_Web.zip | 17974493 | A73F10C5099965D350EB3AB87299815278E5BD02ECE4ECCFC3DF0418648CAC4F |
| ArmorTurretTD_0.3.0.0_Android.apk | 64779499 | 7E20762F1AB53D6B88844CB114937A2E6B2DB4C70462570E6819B8CEE19B0121 |
| ArmorTurretTD-Windows.pck | 12296692 | 2F805B5F96D76B2DBA8F174E438E7507BEABC819A7B52410266E4D8A90898ABD |
| ArmorTurretTD-Android.pck | 12296692 | 2F805B5F96D76B2DBA8F174E438E7507BEABC819A7B52410266E4D8A90898ABD |
| SHA256SUMS.txt | 579 | 879D3B7385E88920A7140ABF5512D847A3838D0D7183A58617877C4E0CAF9AF0 |
