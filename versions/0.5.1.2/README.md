# Armor Turret TD 0.5.1.2

2026-12-31 · 리메이크 · 본편 태그 `v0.5.1.2` · [정식 배포](https://github.com/henerd/ArmorTurretTD-Archive/releases/tag/0.5.1.2)

웨이브 중에 설치하는 포탑 8종에 건설 표시를 추가했습니다.

- 공사 중인 포탑은 조명이 꺼지고 어두워집니다. 포탑 둘레에 황금색 사선과 UNDER CONSTRUCTION 문구가 흐르는 띠가 나타납니다.
- 포탑을 선택하지 않아도 남은 시간과 건설 진행률을 확인할 수 있습니다.
- 완공하거나 웨이브가 끝나면 건설 표시가 사라지고 포탑의 색과 조명이 돌아옵니다.

기존 건설 시간과 준비 단계 즉시 설치는 그대로입니다. Windows·Android 사용자는 기존 런처에서 업데이트 확인 후 시작하세요.

## 검증

Godot 4.7.1로 빌드했습니다. 무음 회귀 시험 24종을 통과했고 Windows, Android 에뮬레이터, Web에서 전장 선택 화면과 종료 확인창을 검증했습니다. Android 버전 코드는 50102입니다.

![Android 런처](launcher.png)

![전장 선택](screenshot.png)

![종료 확인](confirm.png)

## 배포 파일 검증 정보

| 파일 | 크기 (B) | SHA-256 |
|---|---:|---|
| ArmorTurretTD_0.5.1.2_source.zip | 23912888 | DEBD3D3FB30DA588BA16B7359CD6C698365E493041F826A675F859679D45D73B |
| ArmorTurretTD_0.5.1.2_Windows.zip | 53436692 | 5BDCCAE3E5206C6B397F6D6AD8C835811E54F29F1226F9017B93495560EFFF71 |
| ArmorTurretTD_0.5.1.2_Web.zip | 21285339 | 266E136E3C6049BB4F490C16A05AEFEF89E58856FC9D3C0A9D3E7D3284C3D499 |
| ArmorTurretTD_0.5.1.2_Android.apk | 68231128 | B20D456B1D50839707688AA6EFB0AE74F2ACB111CA54CC1139DD9D1CDC753555 |
| ArmorTurretTD-Windows.pck | 15740128 | 26EDCABCCA1DF51BBE7349EEC37CC52B33258DE9A4D7587BE4915FA994E19E86 |
| ArmorTurretTD-Android.pck | 15740128 | 26EDCABCCA1DF51BBE7349EEC37CC52B33258DE9A4D7587BE4915FA994E19E86 |
| SHA256SUMS.txt | 579 | 1AEFC0232F8BDC670BF2A1DE4BDDD24B4C36BD73A12EB5C101301A08B6A4B9BB |
