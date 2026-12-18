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

## 혼불 — 야행꾼 7인 전용 (sprites/fx_honbul_*.png)

원본은 같은 open-RPGFXS(CC0 1.0) 시트이며, 야행꾼마다 다른 원본 애니메이션을 골라
3색 램프(어두운 테두리 → 몸통색 → 심지)로 다시 칠하고, 작은 픽업에서도 혼불로 읽히도록
부드러운 글로우를 프레임에 구워 넣었습니다. 64px 셀 · 8열 · pingpong(왕복) 또는 loop.
가공 스크립트: tools/gy_pack_honbul.py

| 게임 파일 | 야행꾼 | 원본 코드 | 원본 이름 | 원본 프레임 → 사용 | 팔레트 |
|---|---|---|---|---|---|
| sprites/fx_honbul_seolhwa.png | 설화 | ORFX-04-008-01 | 이그나이트 · 고열형 | 49 → 24 | 금빛 #e8b44a |
| sprites/fx_honbul_miho.png | 미호 | ORFX-04-001-03 | 파이어볼 · ABCDF · 강도 보완 | 52 → 20 | 자홍 #ff64c8 |
| sprites/fx_honbul_muyeong.png | 무영 | ORFX-09-001-03 | 그림자 · 안쪽 수렴 | 48 → 18 | 남보라 #5a6cff |
| sprites/fx_honbul_dueok.png | 두억 | ORFX-07-007-00 | 불 보호 · 시작 보존 | 30 → 22 | 진홍·호박 #ff5a2a |
| sprites/fx_honbul_bari.png | 바리 | ORFX-09-008-00 | 마력 흡수 · 마나 수렴 원형 | 48 → 18 | 옥색 #3fe0c8 |
| sprites/fx_honbul_cheoyong.png | 처용 | ORFX-06-001-03 | 바람 · 접선 탈락 뒤 작은 수렴 나선 | 14 → 16 | 에메랄드 #46d98a |
| sprites/fx_honbul_cheongnang.png | 청낭 | ORFX-07-010-00 | 그림자 보호 · 시작 보존 | 30 → 26 | 전기 파랑·금 #5ec8ff |

## BGM — zuujis-cc0 OpenGameArt Music 미러 (CC0 1.0)

OpenGameArt에 CC0 1.0으로 공개된 곡을 GitHub `zuujis-cc0/opengameart-music-*` 저장소에서 내려받아
(https://raw.githubusercontent.com/zuujis-cc0/<repo>/main/<path>), `ffmpeg`로 **64 kbps 모노 MP3**로 변환하고
1MB 이하가 되도록 105초 안팎으로 다듬었습니다(2.2초 페이드아웃). 원본 곡의 저작권자는 아래 표에 그대로 적었습니다.
가공 스크립트: tools/gy_pack_props.py 옆의 커맨드(`ffmpeg -i <src> -t <sec> -ac 1 -ar 44100 -c:a libmp3lame -b:a 64k <out>`).

| 게임 파일 | 사용처 | GitHub 저장소 | 곡 제목 | 작가 | 원문 출처 |
|---|---|---|---|---|---|
| bgm/lobby.mp3 | 로비 | zuujis-cc0/opengameart-music-39 (`oriental-somber/orientalsomber_0.ogg`) | Oriental Somber | Tozan | https://opengameart.org/content/oriental-somber |
| bgm/stage_seonang.mp3 | 스테이지 · 안개 서낭길 | zuujis-cc0/opengameart-music-77 (`asianoriental1/asianoriental1_0.ogg`) | Asianoriental1 | Tozan | https://opengameart.org/content/asianoriental1 |
| bgm/stage_pond.mp3 | 스테이지 · 폐궁의 연못 | zuujis-cc0/opengameart-music-75 (`orient-tune-again/tuneorient2_0.ogg`) | Orient Tune Again | Tozan | https://opengameart.org/content/orient-tune-again |
| bgm/stage_gate.mp3 | 스테이지 · 저승 문턱 | zuujis-cc0/opengameart-music-80 (`dark-shrine-loop/qubodup-yd-DarkShrineLoop-OpenGameArt.mp3`) | Dark Shrine Loop | qubodup (yd) | https://opengameart.org/content/dark-shrine-loop |
| bgm/stage_snow.mp3 | 스테이지 · 설산 당집 | zuujis-cc0/opengameart-music-81 (`snowfall/Snowfall (Looped ver.)_0.ogg`) | Snowfall (Looped ver.) | Kistol | https://opengameart.org/content/snowfall |
| bgm/battle.mp3 | 보름달 · 반달 · 그믐달 (전투 격화) | zuujis-cc0/opengameart-music-77 (`asianoriental2/asianoriental2_0.ogg`) | Asianoriental2 | Tozan | https://opengameart.org/content/asianoriental2 |
| bgm/boss.mp3 | 보스전 | zuujis-cc0/opengameart-music-74 (`great-boss/Great Boss_0.ogg`) | Great Boss | Spring Spring | https://opengameart.org/content/great-boss |
| bgm/blood.mp3 | 핏빛 달 · 핏빛 저주 | zuujis-cc0/opengameart-music-40 (`red-moon/red_moon_0.mp3`) | Red Moon | Pro Sensory | https://opengameart.org/content/red-moon |
| bgm/endless.mp3 | 무한 야행 | zuujis-cc0/opengameart-music-78 (`night-prowler/S31-Night Prowler.ogg`) | Night Prowler | section31 | https://opengameart.org/content/night-prowler |
| bgm/bossrush.mp3 | 보스 러시 | zuujis-cc0/opengameart-music-63 (`evil-boss-music/Evil Boss.mp3`) | Evil boss music | Kosmo The Cat | https://opengameart.org/content/evil-boss-music |

## 월드 소품 · 픽업 · 펫 · 유물 아이콘 (sprites/world_props.png, sprites/relic_icons.png)

새 픽업(엽전·회복·보물상자), 지형 소품(장승·등불·항아리·얼음 기둥·신단수 제단·바위 등), 펫, 유물 아이콘은
아래 **CC0 1.0** GitHub 자료를 잘라·키워·틴트해 하나의 아틀라스로 묶었습니다(가공 스크립트: tools/gy_pack_props.py).

| 원본 (GitHub) | 파일 | 작가 | 사용 스프라이트 |
|---|---|---|---|
| zuujis-cc0/free-game-assets-props | `pixel/items.png` | Zuujis (CC0) | 엽전 4프레임(coin0–3), 회복 하트(heal) |
| zuujis-cc0/opengameart-2d-art-24 | `pixel-chest-and-money-redo/.../Brown Chest Closed.png` · `Brown Chest Open.png` | TokyoGeisha | 보물상자(chest, chest_rare, chest_open) |
| zuujis-cc0/opengameart-2d-art-22 | `crystals/Crystals/Crystals/BlueCrystal.png` | IgnasD | 얼음 기둥(icepillar) |
| zuujis-cc0/opengameart-2d-art-14 | `fantastic-pillar-16x64/pillar_01_withshadow.png` | InThePixel | 돌기둥(pillar) |
| zuujis-cc0/opengameart-2d-art-25 | `tree-16x16/tree-dark-green-isaiah658.png` · `pine-tree-16x16/pine-tree-isaiah658.png` | isaiah658 | 나무(tree, pine) |
| zuujis-cc0/free-game-assets-icons | 32개 PNG 아이콘 (128×128 → 64×64) | Zuujis (CC0) | sprites/relic_icons.png 8×4 격자: lantern, honeyjar, iceshard, wind, bolt, vortex, portal, sunburst, wand, leaf, spark, cape, herb, mushroom, compass, hourglass, pendant, crown, heart, pouch, scroll, diamond, amethyst, emerald, ruby, sapphire, topaz, helmet, bone, goldcoin, openbook, orb |

그 밖에 위 표에 없는 world_props.png 스프라이트(jangseung 장승, lantern 등불, jar 항아리, altar 신단수 제단, rock 바위, bones, grass, magnet, club, moonlight, talis_thunder, talis_wind, dash, chaos_tome, pet_crow0/1, pet_dokkaebi0/1, pet_fox0/1, gold_dokkaebi0/1)는
이 프로젝트에서 같은 5단 음영 + 1px 외곽선 픽셀 화풍으로 직접 그렸습니다.

## 그 밖
- 효과음: Web Audio API로 실시간 합성 (외부 음원 없음)
- 폰트: 시스템 폰트 / Galmuri11, Do Hyeon (앱 런타임 로드)
