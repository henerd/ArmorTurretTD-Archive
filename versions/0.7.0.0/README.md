# Armor Turret TD 0.7.0.0

2027-01-02 · 리메이크 · 본편 태그 `v0.7.0.0` · [정식 배포](https://github.com/henerd/ArmorTurretTD-Archive/releases/tag/0.7.0.0)

- 88mm 매복포 ACHT가 추가됐습니다. 설치할 때 사격 방향을 지정하며 준비 중에 방향을 바꿀 수 있습니다. 좌우 7도씩 선회합니다.
- 5초간 교전하지 않으면 은신합니다. 은신 후 첫 발은 관통력이 35%, 피해가 50% 증가합니다. 레벨별 사거리는 20·24·28m, 탄속은 100·120·140m/s이며 기본 장전 시간은 2.5초입니다. 전용 발포음과 은신·탄피 효과음도 추가했습니다.
- 탄종별 수평 탄속에 맞춰 포신 고각과 포탄 낙차를 계산합니다. 구경에 따라 피격 효과의 크기가 달라지고 관통·비관통·도탄 연출을 구분했습니다.
- SALVO 연막탄이 도착하기 전 표적이 된 포탑에 조준 표시가 나타납니다.

기존 Windows·Android 사용자는 런처에서 업데이트 확인 후 시작하세요.

## 검증

Godot 4.7.1로 빌드했습니다. 무음 회귀 시험 28종을 통과했고 Windows, Android 에뮬레이터, Web에서 전장 선택 화면과 종료 확인창을 검증했습니다. Android 버전 코드는 70000입니다.

![Android 런처](launcher.png)

![전장 선택](screenshot.png)

![종료 확인](confirm.png)

## 배포 파일 검증 정보

| 파일 | 크기 (B) | SHA-256 |
|---|---:|---|
| ArmorTurretTD_0.7.0.0_source.zip | 31321983 | 93359247734800BEF50EAD591B01FBDEFD93D9155DDF2B96C86FCA5583F6ED8C |
| ArmorTurretTD_0.7.0.0_Windows.zip | 57208851 | C740DC16483E43DAC76FF7C7AF7457338ACAF71E4B9CAA059F2C468A17B66CFC |
| ArmorTurretTD_0.7.0.0_Web.zip | 25058379 | 7A2FA8083673F17D7FEFC7A2B7AD940131E44BD95EE80C7463B745D6F079381E |
| ArmorTurretTD_0.7.0.0_Android.apk | 72307262 | CFDDA87F571B4AE1AB63F06428D4B754AA581AA6E7BBD6561E36072D31CF42D0 |
| ArmorTurretTD-Windows.pck | 19889692 | 2D3AE256881CE7807EDF9246649CF904BE6129FE3B1BB1F18D5E93690F2D1E8D |
| ArmorTurretTD-Android.pck | 19889692 | 2D3AE256881CE7807EDF9246649CF904BE6129FE3B1BB1F18D5E93690F2D1E8D |
| SHA256SUMS.txt | 579 | 97EE524EC8B421612F99A35876FD9873E6371E184BF10940145D923E749AA0FE |
