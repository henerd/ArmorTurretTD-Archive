# Armor Turret TD 0.2.0.1

2026-12-28 · 리메이크 · 본편 태그 `v0.2.0.1` · [정식 배포](https://github.com/henerd/ArmorTurretTD-Archive/releases/tag/0.2.0.1)

## 3D 전장과 네이티브 런처

- Windows와 Android에서 실행할 때마다 최신 정식 게임 팩을 확인합니다. 업데이트가 끝나면 **게임 시작**을 누르세요. 연결이 끊겨도 설치된 버전으로 플레이할 수 있습니다.
- 4m 사각형·육각형 격자에서 포탑 6종을 배치하세요. 신속 방어와 국경·적토·설원, 원본 3개 작전을 합쳐 65웨이브입니다.
- WASP의 교대 사격과 16발 탄창, HOUND의 과열과 화재, 탄약 보급·연구·궤도 제압·장갑 파쇄를 적용했습니다.

## 설치

[Windows ZIP](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.2.0.1/ArmorTurretTD_0.2.0.1_Windows.zip) · [Android APK](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.2.0.1/ArmorTurretTD_0.2.0.1_Android.apk) · [Web ZIP](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.2.0.1/ArmorTurretTD_0.2.0.1_Web.zip)

- Windows는 ZIP을 풀어 `ArmorTurretTD.exe`를 실행하세요. Android는 ARM64 또는 x86_64에서 APK를 설치하세요. 0.2.0.0 네이티브 런처가 있으면 그대로 실행하면 됩니다. 두 PCK는 런처가 자동으로 받습니다.
- Android APK는 기존 테스트 키로 서명했습니다. 같은 서명의 원본 0.3.0-alpha가 설치되어 있으면 해당 앱을 교체합니다. 원본 저장 기록의 호환은 확인되지 않았습니다. 이전 리메이크 0.1.1.0과는 앱 ID가 다릅니다.
- Web ZIP은 압축을 풀어 로컬 HTTP 서버에서 `index.html`을 여세요.
- [게임 소스](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.2.0.1/ArmorTurretTD_0.2.0.1_source.zip)는 본편 태그 `v0.2.0.1` 기준입니다. 파일별 SHA-256은 [검증 목록](https://github.com/henerd/ArmorTurretTD-Archive/releases/download/0.2.0.1/SHA256SUMS.txt)에서 확인할 수 있습니다.

## 검증

Godot 4.7.1로 빌드했습니다. 무음 회귀 시험 14종을 통과했고 Windows, Android 에뮬레이터, Web에서 신속 방어 전장을 확인했습니다. Android 버전 코드는 20001입니다.

![Android 런처](launcher.png)

![신속 방어](screenshot.png)

## 배포 파일 검증 정보

| 파일 | 크기 (B) | SHA-256 |
|---|---:|---|
| ArmorTurretTD_0.2.0.1_source.zip | 10737604 | 9AB53AAEDDD14BDE4568F6E19CAF60FF79DAF7E123459290E48F7409E889D4F4 |
| ArmorTurretTD_0.2.0.1_Windows.zip | 51786233 | 29AD071F8D1D3257DD2A98A9E9AA63E0664CA0D4413C22E5B6CE8E80DEAFE99F |
| ArmorTurretTD_0.2.0.1_Web.zip | 19636213 | F1ECF84FE9B22CC6F1270C5741DF09DE347FCCFF9C614E665645BA3A94438DFB |
| ArmorTurretTD_0.2.0.1_Android.apk | 66390694 | 24AAF37CCFB2CA72B47D604863A22E96B6D1F9980157E60E0029FA5226564C07 |
| ArmorTurretTD-Windows.pck | 13914184 | C452A9A9522F84CDE06808C7A9645230A4230897E3F3945B31A273FDF5C0DBF3 |
| ArmorTurretTD-Android.pck | 13914184 | C452A9A9522F84CDE06808C7A9645230A4230897E3F3945B31A273FDF5C0DBF3 |
| SHA256SUMS.txt | 579 | D3DF2C59757CFA168BD0E826E7DE4BCC8CA34C4364EE90E5FFD247D0091B07AE |
