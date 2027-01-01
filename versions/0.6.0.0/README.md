# Armor Turret TD 0.6.0.0

2027-01-01 · 리메이크 · 본편 태그 `v0.6.0.0` · [정식 배포](https://github.com/henerd/ArmorTurretTD-Archive/releases/tag/0.6.0.0)

- 추가 전장에서 사막 고속도로와 여울 방어선을 선택해 설치할 수 있습니다. 시작 시 목록만 확인하며, 설치한 전장은 오프라인에서도 플레이할 수 있습니다.
- 기존 적 전차 5종의 외형을 개선하고 바퀴와 궤도, 선회와 가감속에 따른 차체·포탑 움직임을 추가했습니다.
- 무한 모드 청솔 고개에 8웨이브부터 RAM 01, 14웨이브부터 RAM 02, 17웨이브부터 SALVO, 20웨이브부터 RAM 03이 등장합니다.
- RAM의 정면 방벽은 차체와 따로 파괴됩니다. SALVO는 이동하면서 포탑 한 기에 연막탄을 세 발 발사합니다. 첫 착탄부터 4초간 해당 포탑의 명중률이 평소의 20%로 떨어집니다.
- 차량별 주행음과 방벽·연막 효과음, 청솔 고개 시추기와 보급기지 환경음을 추가했습니다.

기존 Windows·Android 사용자는 런처에서 업데이트 확인 후 시작하세요.

## 검증

Godot 4.7.1로 빌드했습니다. 무음 회귀 시험 25종을 통과했고 Windows, Android 에뮬레이터, Web에서 전장 선택 화면과 종료 확인창을 검증했습니다. Android 버전 코드는 60000입니다.

![Android 런처](launcher.png)

![전장 선택](screenshot.png)

![종료 확인](confirm.png)

## 배포 파일 검증 정보

| 파일 | 크기 (B) | SHA-256 |
|---|---:|---|
| ArmorTurretTD_0.6.0.0_source.zip | 30672064 | D4CC53980787A8795CAC2731DD9DBCEA8AD594E114F0155807AA0E1E6F3C995F |
| ArmorTurretTD_0.6.0.0_Windows.zip | 56217429 | B0513DDB6B3EF46DE105DB50AB0A552058F3E8AF77DB5E3DC6ACF53758E085CB |
| ArmorTurretTD_0.6.0.0_Web.zip | 24069251 | B515D95EFBEE7BA9EBD56834DA0552C1CC753A8D37CFE1F6F2B20D743E34B02D |
| ArmorTurretTD_0.6.0.0_Android.apk | 71281131 | 9205FD93AB1FD3A614FEE8631243BA8E257F547D2606518D3188973EFF5E8C42 |
| ArmorTurretTD-Windows.pck | 18857272 | 7E9D6234592BE7A259025DA7F69DC0A26EE8500379F69963706AB3007B2DA5C0 |
| ArmorTurretTD-Android.pck | 18857272 | 7E9D6234592BE7A259025DA7F69DC0A26EE8500379F69963706AB3007B2DA5C0 |
| SHA256SUMS.txt | 579 | 3210DD3023B4C61455B5CC679EFDFE0199079BE2DAA71C837A0CA0AB5923C6CF |
