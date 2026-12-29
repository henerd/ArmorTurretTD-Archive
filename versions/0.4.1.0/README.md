# Armor Turret TD 0.4.1.0

2026-12-30 · 리메이크 · 본편 태그 `v0.4.1.0` · [정식 배포](https://github.com/henerd/ArmorTurretTD-Archive/releases/tag/0.4.1.0)

기존 Windows·Android 런처에서 업데이트 확인 후 **게임 시작**을 누르세요. 처음 설치한다면 Windows ZIP 또는 Android APK를 받으세요.

**저장 안내**  러시 진행 상황은 이어집니다. 무한 모드는 수급 방식이 달라져 새 판으로 시작합니다. 이전 무한 저장 파일과 최고 기록은 유지합니다.

- 설계도를 고르는 동안 길게 누르고 끌면 이동합니다. PC는 우클릭으로 이동하고 휠클릭으로 회전합니다. 모바일에서는 두 손가락으로 이동합니다. 조작을 마치고 손을 떼도 설계도가 놓이지 않습니다.
- 모듈을 지원하는 포탑은 슬롯 3개를 사용합니다. 중복 장착은 불가합니다. 아이콘을 눌러 효과와 능력치 변화를 확인하세요. 해제비는 기존 가격의 10%이고 교체 시 새 장착비를 더합니다.
- 청솔 고개에서는 두 시추기가 초당 115를 생산합니다. 새 시추기 건설 시 50초간 전체 생산이 멈춥니다. 강화 시 3초간 해당 기기만 멈춥니다. 보급기지 공사는 생산에 영향을 주지 않습니다.
- 포탑 회수로 한도를 넘어도 환급액을 모두 쓸 수 있습니다. 보유량이 한도 아래로 내려가면 생산을 재개합니다.
- WASP 발당 비용은 AP 6, APCR 9, HE 6입니다. 무한 모드 SIEGE는 Lv.4 HESH 이후 공격력 또는 연사력을 Lv.7까지 특화할 수 있습니다.
- 발포음 8종과 장전음 2종을 교체했습니다. IBIS는 전용 발포음을 쓰고 HOUND는 과열과 냉각만 적용합니다.

게임 내 설정 → 제작 정보에서 음원 출처와 고지를 확인할 수 있습니다.

## 검증

Godot 4.7.1로 빌드했습니다. 무음 회귀 시험 21종을 통과했고 Windows, Android 에뮬레이터, Web에서 전장 선택 화면과 종료 확인창을 검증했습니다. Android 버전 코드는 40100입니다.

![Android 런처](launcher.png)

![전장 선택](screenshot.png)

![종료 확인](confirm.png)

## 배포 파일 검증 정보

| 파일 | 크기 (B) | SHA-256 |
|---|---:|---|
| ArmorTurretTD_0.4.1.0_source.zip | 21994419 | E178DEA8E5E39209A8BF330924A9D5B0945BA39E3CD16BE5CE6FA1EC3E8A84C9 |
| ArmorTurretTD_0.4.1.0_Windows.zip | 51878055 | 33B91DBD9C6B7690140AC1DDE80D7F2896A998B4CD06E12B8B32A8E3F976046E |
| ArmorTurretTD_0.4.1.0_Web.zip | 19727347 | 3F896CD66894612D0885AB229EEBB8425C98A45F3682931966F299E4471DB857 |
| ArmorTurretTD_0.4.1.0_Android.apk | 66564018 | 9FA4F55D067BA6357337FAEB2266713729B60DE532BC228F0B3CF059B51542A5 |
| ArmorTurretTD-Windows.pck | 14070136 | 384E8951FB54615A1B4BE3BA08D7ACA51DF18FC652832ED4BB9EE730F696C01B |
| ArmorTurretTD-Android.pck | 14070136 | 384E8951FB54615A1B4BE3BA08D7ACA51DF18FC652832ED4BB9EE730F696C01B |
| SHA256SUMS.txt | 579 | 99E1DB2765525A891A17332D1C76F6337FC01C5A9F44DC0442161BDA99CCEBB8 |
