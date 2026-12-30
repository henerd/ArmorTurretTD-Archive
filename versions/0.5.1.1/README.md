# Armor Turret TD 0.5.1.1

2026-12-31 · 리메이크 · 본편 태그 `v0.5.1.1` · [정식 배포](https://github.com/henerd/ArmorTurretTD-Archive/releases/tag/0.5.1.1)

청솔 고개의 기지와 시추기가 지면에 고정됩니다. 카메라를 돌려 건물의 옆면과 뒷면을 살펴볼 수 있습니다.

- 무한 모드에서 시추기와 보급기지를 건설하면 크레인과 용접 작업, 남은 시간과 진행률이 표시됩니다. 기존 생산량과 건설 비용은 그대로입니다.
- GEMINI의 크기를 기존의 65%로 줄이고 포구와 배기 위치를 맞췄습니다.
- GEMINI를 선택하면 주황색 충전, 빨간색 냉각, 하늘색 장전 순으로 육각 게이지가 바뀝니다. RANGER·IBIS·SIEGE는 장전이 끝나면 흰색으로 표시됩니다.
- 무한 모드의 기본 레벨은 채운 칸으로, 특화 단계는 같은 색의 테두리로 구분합니다.
- WASP 발포음은 기존의 50%, IBIS·GEMINI·SIEGE 포성은 140%, GEMINI 냉각·배연음은 130%, IBIS 착탄음은 70%로 조정했습니다.

기존 Windows·Android 사용자는 런처에서 업데이트 확인 후 시작하세요.

## 검증

Godot 4.7.1로 빌드했습니다. 무음 회귀 시험 24종을 통과했고 Windows, Android 에뮬레이터, Web에서 전장 선택 화면과 종료 확인창을 검증했습니다. Android 버전 코드는 50101입니다.

![Android 런처](launcher.png)

![전장 선택](screenshot.png)

![종료 확인](confirm.png)

## 배포 파일 검증 정보

| 파일 | 크기 (B) | SHA-256 |
|---|---:|---|
| ArmorTurretTD_0.5.1.1_source.zip | 23888631 | AD5757607306CC9AE7E55B6960EFA9C40328FDDEA72CAD357F879CB28EB30AE9 |
| ArmorTurretTD_0.5.1.1_Windows.zip | 53427313 | AE9495C5D66FFE878BDB680B078F5B616A0B25C43D24288460F5798155D9F59A |
| ArmorTurretTD_0.5.1.1_Web.zip | 21275886 | AC93B862C18F0133A5074D2F558CAC03F4D74B1B4EBD433AD400681C6A1C4E64 |
| ArmorTurretTD_0.5.1.1_Android.apk | 68222538 | 277D801C6687F68185832C0BC95936BEF7114958B8551C027A38527DAAF67A30 |
| ArmorTurretTD-Windows.pck | 15730480 | 7DB55A43A59A6952C26AE6A9F608AF5FA7894642D73E197A36A4ECC4CA227212 |
| ArmorTurretTD-Android.pck | 15730480 | 7DB55A43A59A6952C26AE6A9F608AF5FA7894642D73E197A36A4ECC4CA227212 |
| SHA256SUMS.txt | 579 | 1C43A497CD3BC949CF1C81AC2D9B95E37EC046DDC543480DFE11B43AAEB1020F |
