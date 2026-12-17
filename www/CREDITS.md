# 그믐야행 · 스프라이트 출처 (CREDITS)

이 미니앱의 캐릭터·요괴·보스 그림은 이 프로젝트에서 직접 그린 2D 비트맵이며,
**전투 이펙트(무기·스킬·부적 결계·각성 스킬)** 는 아래 오픈소스 스프라이트 시트를 가공해 사용했습니다.

## 이펙트 스프라이트 — open-RPGFXS

- 저장소: https://github.com/vetyj2/open-RPGFXS
- 라이선스: **CC0 1.0 Universal (Public Domain Dedication)**
- 원본: 384×384 프레임 그리드 시트 → 3:1 격자 그대로 128/192px 셀로 축소·재배치(8열), 앞뒤 빈 프레임 제거, 일부는 색상(hue) 회전.
- 가공 스크립트: tools/gy_pack_fx.py

| 게임 파일 | 원본 코드 | 원본 이름 | 원본 프레임 → 사용 | 색조 |
|---|---|---|---|---|
| sprites/fx_arrow.png | ORFX-01-001-03 | 화살 · 1발 · 일반 명중 | 47 → 18 | - |
| sprites/fx_arrow_red.png | ORFX-01-017-03 | 화살 · 1발 · 출혈 | 47 → 18 | - |
| sprites/fx_beam.png | ORFX-04-009-03 | 번개 · 오른쪽 연속 방전 | 42 → 13 | - |
| sprites/fx_bolt.png | ORFX-04-007-03 | 번개 · 짧은 단발 방전 | 14 → 8 | - |
| sprites/fx_boom.png | ORFX-04-004-03 | 폭발 | 20 → 14 | - |
| sprites/fx_charm.png | ORFX-01-002-03 | 단검 투척 | 37 → 16 | - |
| sprites/fx_fire.png | ORFX-04-001-03 | 파이어볼 · ABCDF · 강도 보완 | 52 → 19 | - |
| sprites/fx_frost.png | ORFX-04-005-03 | 얼음 파쇄 | 30 → 21 | - |
| sprites/fx_heal.png | ORFX-07-001-03 | 치유 | 38 → 24 | - |
| sprites/fx_hit.png | ORFX-09-019-03 | 최신 피격입자 추가 · 승인음 2·3·2 · L004 | 63 → 21 | - |
| sprites/fx_light.png | ORFX-09-003-03 | 빛 · 정화 파동 | 30 → 10 | - |
| sprites/fx_magic.png | ORFX-09-002-03 | 마법진 | 48 → 24 | - |
| sprites/fx_magicgold.png | ORFX-09-002-03 | 마법진 | 48 → 24 | +120° |
| sprites/fx_magicteal.png | ORFX-09-002-03 | 마법진 | 48 → 24 | -100° |
| sprites/fx_orb.png | ORFX-09-008-00 | 마력 흡수 · 마나 수렴 원형 | 48 → 22 | +65° |
| sprites/fx_quake.png | ORFX-05-007-00 | 폭열암석 · 균열과 돌 충돌 | 118 → 22 | - |
| sprites/fx_shock.png | ORFX-09-004-03 | 충격파 | 18 → 11 | - |
| sprites/fx_slash.png | ORFX-03-001-03 | 얇은 곡선 검격 | 24 → 8 | - |
| sprites/fx_slash_dark.png | ORFX-03-003-03 | 검격 · 그림자·어둠 | 35 → 8 | - |
| sprites/fx_slash_wide.png | ORFX-03-004-03 | 기본 날카로운 겹호 | 35 → 7 | - |
| sprites/fx_slash_x.png | ORFX-03-008-03 | 물리 · 얕은 곡선 교차 베기 | 27 → 7 | - |
| sprites/fx_smash.png | ORFX-02-001-03 | 물리 타격 · 둔격 | 16 → 10 | - |
| sprites/fx_stone.png | ORFX-01-004-03 | 05 · 돌 투척 · 충격 파쇄 | 36 → 9 | - |
| sprites/fx_thunder.png | ORFX-04-013-05 | 전기 · 표적 상공 구름 응집 후 낙뢰 | 44 → 16 | - |
| sprites/fx_void.png | ORFX-09-001-03 | 그림자 · 안쪽 수렴 | 48 → 22 | - |
| sprites/fx_ward.png | ORFX-07-003-03 | 보호 · 다중 실드 파동 | 30 → 13 | -100° |
| sprites/fx_wind.png | ORFX-06-001-03 | 바람 · 접선 탈락 뒤 작은 수렴 나선 | 14 → 9 | - |

## 그 밖
- BGM·효과음: Web Audio API로 실시간 합성 (외부 음원 없음)
- 폰트: 시스템 폰트 / Galmuri11, Do Hyeon (앱 런타임 로드)
