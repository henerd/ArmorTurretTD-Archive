# Armor Turret TD 0.2.1.0

2026-12-28 · 리메이크 · 본편 태그 `v0.2.1.0` · [정식 배포](https://github.com/henerd/ArmorTurretTD-Archive/releases/tag/0.2.1.0)

## 적 차량과 전투음

- 적 지상 차량 5종의 차체와 포탑, 주행부를 다시 만들었습니다.
- 포탑과 탄종에 따라 포성 7종을 구분하고 RANGER와 TITAN의 거친 고음을 줄였습니다. 비관통, 부분 관통, 관통, 도탄, 고폭탄, 지면 탄착, 차량 격파에 각각 다른 소리를 적용했습니다.
- 첫 포탑에 탄약이 없을 때 보급 위치를 안내합니다. 탄약 구매와 자원 규칙은 그대로입니다.

## 기존 플레이어

Windows나 Android에서 네이티브 런처를 다시 열거나 **다시 확인**을 누르세요. **v0.2.1.0**이 표시되면 **게임 시작**을 누르세요. 게임 팩만 갱신하면 되며 Android 설정의 앱 버전은 그대로입니다. 진행 중인 전투는 중간 저장되지 않으니 전투를 마친 뒤 앱을 다시 여세요.

## 설치

[Windows ZIP](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.2.1.0/ArmorTurretTD_0.2.1.0_Windows.zip) · [Android APK](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.2.1.0/ArmorTurretTD_0.2.1.0_Android.apk) · [Web ZIP](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.2.1.0/ArmorTurretTD_0.2.1.0_Web.zip)

- Windows는 ZIP을 풀어 `ArmorTurretTD.exe`를 실행하세요. Android는 ARM64 또는 x86_64에서 APK를 설치하세요. 0.2.0.0 또는 0.2.0.1 네이티브 런처가 있으면 그대로 실행하면 됩니다. 두 PCK는 런처가 자동으로 받습니다.
- Android APK는 기존 테스트 키로 서명했습니다. 같은 서명의 원본 0.3.0-alpha가 설치되어 있으면 해당 앱을 교체합니다. 원본 저장 기록의 호환은 확인되지 않았습니다. 이전 리메이크 0.1.1.0과는 앱 ID가 다릅니다.
- Web ZIP은 압축을 풀어 로컬 HTTP 서버에서 `index.html`을 여세요.
- [게임 소스](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.2.1.0/ArmorTurretTD_0.2.1.0_source.zip)는 본편 태그 `v0.2.1.0` 기준입니다. 파일별 SHA-256은 [검증 목록](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.2.1.0/SHA256SUMS.txt)에서 확인할 수 있습니다.

## 검증

Godot 4.7.1로 빌드했습니다. 무음 회귀 시험 14종을 통과했고 Windows, Android 에뮬레이터, Web에서 신속 방어 전장을 확인했습니다. Android 버전 코드는 20100입니다.

![Android 런처](launcher.png)

![신속 방어](screenshot.png)

## 배포 파일 검증 정보

| 파일 | 크기 (B) | SHA-256 |
|---|---:|---|
| ArmorTurretTD_0.2.1.0_source.zip | 10795898 | 2930B6A39A334E9749557354509CA2633465F99FA5F906CB12110B5A7CBE1CDB |
| ArmorTurretTD_0.2.1.0_Windows.zip | 49510347 | 0762DB5EF9C288DDBE323633C54D0491800A87A04C5EEF423D5399B01CD3E7DB |
| ArmorTurretTD_0.2.1.0_Web.zip | 17359648 | 95C820A994E5BA3ECA61F87BF8339AA41E3F5FF419C48F8504175DE47BCE643F |
| ArmorTurretTD_0.2.1.0_Android.apk | 64126910 | E2569073D485109C65F8F0CFC1DF4E3F73282D5B343794DD76ADF2A90020903F |
| ArmorTurretTD-Windows.pck | 11650672 | 1B020B4B1F63D100C024119B7F6F1BA5B5BD38F05109D82ACC7CB30DF3E4B6D3 |
| ArmorTurretTD-Android.pck | 11650672 | 1B020B4B1F63D100C024119B7F6F1BA5B5BD38F05109D82ACC7CB30DF3E4B6D3 |
| SHA256SUMS.txt | 579 | B8FFADA2EEEE96D679FDC60FCA96E81E11917A8FFF1C839671914E9A36931FC5 |
