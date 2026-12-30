# Armor Turret TD 0.4.1.1

2026-12-30 · 리메이크 · 본편 태그 `v0.4.1.1` · [정식 배포](https://github.com/henerd/ArmorTurretTD-Archive/releases/tag/0.4.1.1)

기존 Windows·Android 런처에서 업데이트 확인이 끝나면 **게임 시작**을 누르세요. 처음 설치하는 분은 Windows ZIP 또는 Android APK를 받으세요.

- 청솔 고개에서 확대했을 때 본부와 각 시설을 화면 중앙까지 옮길 수 있습니다. 시추기는 20%, 보급기지는 15% 커졌고 시추탑 위쪽을 눌러도 해당 시설이 열립니다.
- 웨이브와 생명 수치를 키웠습니다. 생명이 8 이하로 떨어지면 방패가 빨간색으로 바뀝니다.
- 생산 중에는 상승 그래프, 가득 차면 보급 상자, 한도 초과 시에는 경고 삼각형을 같은 위치에 표시합니다.
- 미연구 포탑에 빗금과 자물쇠를 추가했습니다. 카드를 한 번 누르면 연구하고 다시 누르면 설계도를 놓을 수 있습니다.

기존 런처의 게임 팩을 업데이트해도 Android 설정에 표시되는 앱 버전은 그대로입니다. 앱 자체도 갱신하려면 이 버전의 APK를 기존 앱 위에 설치하세요.

## 검증

Godot 4.7.1로 빌드했습니다. 무음 회귀 시험 21종을 통과했고 Windows, Android 에뮬레이터, Web에서 전장 선택 화면과 종료 확인창을 검증했습니다. Android 버전 코드는 40101입니다.

![Android 런처](launcher.png)

![전장 선택](screenshot.png)

![종료 확인](confirm.png)

## 배포 파일 검증 정보

| 파일 | 크기 (B) | SHA-256 |
|---|---:|---|
| ArmorTurretTD_0.4.1.1_source.zip | 22003949 | 2F2B3ECF46EBBCFFECE355699DFF254E0C48A35A20626EFBDE87C9A95FB5A9FD |
| ArmorTurretTD_0.4.1.1_Windows.zip | 52360435 | 2AE1396C07FC2FCE71037D4087B80A99E72CDE3DBBEBF062DA84BDA988853A28 |
| ArmorTurretTD_0.4.1.1_Web.zip | 20209480 | 895FAFA6A6735B2328DADFA635493D8F84C54C44254ECBC1005881F7A86AFEEB |
| ArmorTurretTD_0.4.1.1_Android.apk | 67052901 | 9C2A1D5F5F5683B4A45F380E33EEE1AE242ECF3872FC5E492C0CAACA4A8AFBEF |
| ArmorTurretTD-Windows.pck | 14555840 | D7AB6239F160F773BB4311C051470A5F1B2073519C82D83354818F285A11E9AE |
| ArmorTurretTD-Android.pck | 14555840 | D7AB6239F160F773BB4311C051470A5F1B2073519C82D83354818F285A11E9AE |
| SHA256SUMS.txt | 579 | 159B2BA8552E21E78F8A8E85F02BF73714B16CED981D4A3E13F341C047CF87BB |
