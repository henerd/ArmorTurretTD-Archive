# Armor Turret TD 0.5.1.0

2026-12-31 · 리메이크 · 본편 태그 `v0.5.1.0` · [정식 배포](https://github.com/henerd/ArmorTurretTD-Archive/releases/tag/0.5.1.0)

장비 3종을 추가했습니다. 포탑 상세에서 빈 슬롯을 누르면 장착할 수 있는 모듈과 능력치 변화를 확인할 수 있습니다.

- 강화 장전기 · RANGER와 SIEGE의 일반 장전 시간이 10% 줄어듭니다.
- 신속 교환 탄창 · WASP, RAPIER, TITAN의 빈 탄창 교환 시간이 15% 줄어듭니다.
- 연속 명중 보정기 · WASP와 RAPIER가 AP 또는 APCR로 같은 적을 연속 관통하면 두 번째 직격 피해가 5%, 세 번째부터 12% 증가합니다.
- 궤도 제압 · HOUND에도 장착할 수 있습니다. 일반 발사 간격만 10% 늘어납니다.
- 장갑 파쇄 · TITAN과 GEMINI에도 장착할 수 있습니다.

기존 Windows와 Android 런처에서 업데이트를 확인한 뒤 게임을 시작하세요. 한 포탑에는 서로 다른 모듈을 최대 3개 장착할 수 있습니다. 해제 비용은 장착비의 10%입니다.

## 검증

Godot 4.7.1로 빌드했습니다. 무음 회귀 시험 23종을 통과했고 Windows, Android 에뮬레이터, Web에서 전장 선택 화면과 종료 확인창을 검증했습니다. Android 버전 코드는 50100입니다.

![Android 런처](launcher.png)

![전장 선택](screenshot.png)

![종료 확인](confirm.png)

## 배포 파일 검증 정보

| 파일 | 크기 (B) | SHA-256 |
|---|---:|---|
| ArmorTurretTD_0.5.1.0_source.zip | 22972843 | E420A0D85CBEB0033055A178FC991C475D98CD5A061F3573D8BDAD41210EF097 |
| ArmorTurretTD_0.5.1.0_Windows.zip | 53463051 | 5A88B01BDF6B2A547064AF747D6E8E4D8ACE56DC383B10C4C4BC86D919431839 |
| ArmorTurretTD_0.5.1.0_Web.zip | 21312198 | 90121311E2B78B649931A8324A832CE02E10AFFF7A3857987FA8D6C0E1FDE36A |
| ArmorTurretTD_0.5.1.0_Android.apk | 68214741 | DECC38422F1F0E6B1D7616BA3898FD6D56139481478FE82A0F3419A8C270DD24 |
| ArmorTurretTD-Windows.pck | 15712576 | 917C5157523C4760CC7A3AAE35316CB226A76A1BFC5D20BCABFE6B245C3AEF90 |
| ArmorTurretTD-Android.pck | 15712576 | 917C5157523C4760CC7A3AAE35316CB226A76A1BFC5D20BCABFE6B245C3AEF90 |
| SHA256SUMS.txt | 579 | 1B992F5F619D157848BD7A96C78937A78BF57242E4D5E82C53A14E4701C3B290 |
