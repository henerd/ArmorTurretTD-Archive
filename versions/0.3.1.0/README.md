# Armor Turret TD 0.3.1.0

2026-12-29 · 리메이크 · 본편 태그 `v0.3.1.0` · [정식 배포](https://github.com/henerd/ArmorTurretTD-Archive/releases/tag/0.3.1.0)

# Armor Turret TD 0.3.1.0

- 전장 선택에서 완주한 맵에 클리어 표시가 붙습니다. 기존 완주 기록도 이어집니다.
- 포탑 설치와 웨이브 완료 시 자동 저장합니다. 전장 관리에서 준비 중인 작전을 별도 수동 슬롯에 저장할 수 있습니다. 전투 중 설치 기록은 일시정지 상태로 불러옵니다.
- 탄종을 선택하면 발사할 때 자원을 사용합니다. 자원 표시 단위를 10배로 조정하고 모듈 슬롯과 장착 효과를 추가했습니다.
- WASP의 80발 탄창과 10초 재장전, IBIS 급탄 동작, 적 편성 및 전투 밸런스를 조정했습니다.
- 전장 준비 표시와 첫 교전 지연을 개선하고 Android 기본 프레임을 60fps로 제한했습니다.

처음 설치할 때는 Windows ZIP을 풀어 EXE를 실행하거나 Android APK를 설치하세요. 기존 네이티브 런처는 시작할 때 게임 팩을 확인합니다. 런처 자체와 시작 설정까지 갱신하려면 새 실행판을 사용하세요. Android는 기존 앱을 삭제하지 않고 업데이트해야 로컬 기록을 유지할 수 있습니다.

## 검증

Godot 4.7.1로 빌드했습니다. 무음 회귀 시험 18종을 통과했고 Windows, Android 에뮬레이터, Web에서 전장 선택 화면과 종료 확인창을 검증했습니다. Android 버전 코드는 30100입니다.

![Android 런처](launcher.png)

![전장 선택](screenshot.png)

![종료 확인](confirm.png)

## 배포 파일 검증 정보

| 파일 | 크기 (B) | SHA-256 |
|---|---:|---|
| ArmorTurretTD_0.3.1.0_source.zip | 11207054 | 69491820C4BB907A02DB1135AB0499A412C76D443D957EEDE05B8A5612CEB744 |
| ArmorTurretTD_0.3.1.0_Windows.zip | 50098970 | 146F2C4DDC8A0BECCD06F5A20D7711460A46AD09D9CD60570E4EDC5FBDD1B1CC |
| ArmorTurretTD_0.3.1.0_Web.zip | 17948802 | 65A836D81174C8C51CCA8F849184F27828C7C8D0808F09C2D12C7C7F476CDC31 |
| ArmorTurretTD_0.3.1.0_Android.apk | 64748578 | F03E0B399CD00C782BC1EB9A57AC4A3327B80EAA128603303185885262B10EC9 |
| ArmorTurretTD-Windows.pck | 12264636 | 7A8932112ECD8A08A9D95C083F2896FA12F9F932192E0F0A787E1934C5009AF8 |
| ArmorTurretTD-Android.pck | 12264636 | 7A8932112ECD8A08A9D95C083F2896FA12F9F932192E0F0A787E1934C5009AF8 |
| SHA256SUMS.txt | 579 | 500CDC69F029690E406621A2E82EFE3C433553E9AD5E6ED2B8BF884EEBAA97BA |
