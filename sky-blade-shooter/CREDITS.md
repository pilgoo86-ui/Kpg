# CREDITS · 비천검무 (sky-blade-shooter)

캐릭터·보스·적 이미지는 이 미니앱을 위해 직접 제작했습니다.
스킬 이펙트(`fx/*.png`)는 아래 **오픈소스(CC0 1.0, 퍼블릭 도메인)** 팩에서 가져와
프레임을 추출·리패킹하고, 캐릭터별 팔레트로 다시 칠해 사용했습니다.

## 1. open-RPGFXS — https://github.com/vetyj2/open-RPGFXS

- 라이선스: **CC0 1.0 Universal** (LICENSE 파일 확인)
- 사용한 원본 이펙트 (spritesheets/):
  - `ORFX-09-002-01` 마법진 → `fx/seal_gold.png`, `fx/seal_night.png`
  - `ORFX-09-003-01` 빛 · 정화 파동 → `fx/purify_wave.png`
  - `ORFX-03-004-01` 기본 날카로운 겹호 → `fx/slash_cyan.png`
  - `ORFX-03-001-01` 얇은 곡선 검격 → `fx/slash_pale.png`
  - `ORFX-03-003-01` 검격 · 그림자·어둠 → `fx/slash_shadow.png`
  - `ORFX-09-001-01` 그림자 · 안쪽 수렴 → `fx/shadow_swirl.png`, `fx/spirit_swirl.png`
  - `ORFX-04-004-01` 폭발 → `fx/fire_blast.png`
  - `ORFX-04-003-01` 얼음 직선탄 · 입체 결정 → `fx/ice_shard.png`
  - `ORFX-04-005-01` 얼음 파쇄 → `fx/ice_shatter.png`
  - `ORFX-04-007-01` 번개 · 짧은 단발 방전 → `fx/bolt_gold.png`
  - `ORFX-02-001-01` 물리 타격 · 둔격 → `fx/blunt_gold.png`
  - `ORFX-09-004-01` 충격파 → `fx/shock_wave.png`
  - `ORFX-07-003-01` 보호 · 다중 실드 파동 → `fx/star_ring.png`
  - `ORFX-09-006-01` 독가스 · 낮고 응집된 연속 분출 → `fx/poison_stream.png`
  - `ORFX-08-001-00` 중독 발현 · 독가스 원형 → `fx/poison_burst.png`
  - `ORFX-09-005-01` 마력 · 연속 에너지 기둥 → `fx/beam_fire.png`, `fx/beam_star.png`,
    `fx/beam_poison.png`, `fx/beam_cyan.png` (90° 회전·중앙 크롭)

## 2. Zuujis free game assets — https://github.com/zuujis-cc0/free-game-assets-effects

- 라이선스: **CC0 1.0 Universal** (LICENSE.txt 확인)
- 사용한 원본 이펙트:
  - `elements/wind_twister` → `fx/wind_twister.png`
  - `elements/fire_pillar` → `fx/fire_column.png`
  - `lightning/sky_strike` → `fx/sky_strike.png`
  - `magic/star_burst` → `fx/star_burst.png`
  - `impacts/hit_sparks` → `fx/spark_hit.png`

## 가공 내용

- 원본 스프라이트시트에서 프레임을 잘라 8열 그리드 PNG로 다시 묶었습니다.
- 프레임 수를 12~24장으로 줄이고(원본 24~72장), 재생 fps를 시트 정의에 맞췄습니다.
- 캐릭터별 팔레트 램프(어두운 색 → 캐릭터 색 → 흰색)로 휘도 기준 색상 재매핑 후
  32~40색으로 양자화했습니다. 원본과 다른 색상은 이 게임의 캐릭터 색에 맞춘 것입니다.
- 빔 시트는 세로 기둥을 90° 회전해 가로로 뻗는 빔 타일로 만들었습니다.

두 팩 모두 CC0(퍼블릭 도메인)이라 상업적 이용·수정·재배포에 제약이 없고 출처 표기는
의무가 아니지만, 제작자에게 감사의 뜻으로 여기에 남깁니다.

---

# v3 추가분 (보스 6–10 · 비트맵 배경 · 스테이지 BGM)

## 3. 보스 6–10 스프라이트 (자체 제작)

`sprites/boss_6.png` ~ `sprites/boss_10.png` — 무명 노승 · 혈매 검귀 · 백뢰 설랑 · 염라대왕 · 태고마제.
이 미니앱을 위해 새로 만든 오리지널 이미지입니다(외부 게임·캐릭터 IP 사용 없음).
보스마다 **통상(1형태) + 격노(2형태)** 2프레임을 가로로 이어 붙인 832×352 스프라이트 시트 1장으로
패킹했고, 생성 이미지의 흰 배경을 제거·256색 양자화해 게임 팔레트에 맞췄습니다.

## 4. 맵 배경 비트맵 아틀라스 — OpenGameArt **CC0 1.0** (GitHub 미러 `zuujis-cc0`)

이전의 절차적 도형(호·직선·원) 배경 렌더링을 **완전히 제거**하고, 아래 오픈소스 CC0 2D 아트를
팔레트 램프로 색조정・타일링・크로스페이드해 3장의 PNG 아틀라스로 패킹했습니다.
게임에서는 이 PNG들만 `ctx.drawImage`로 그립니다(런타임 도형 그리기 0).

- `sprites/bg_sky.png` — 10무대 × 360×560 (하늘·달·구름)
- `sprites/bg_far.png` — 10무대 × 720×560 (원경 산맥·숲, 좌우 타일링)
- `sprites/bg_near.png` — 10무대 × 720×560 (근경 사찰·토리이·벚꽃·대나무·탑·설원·용암 + 지면, 좌우 타일링)

모두 [OpenGameArt](https://opengameart.org)의 CC0(퍼블릭 도메인) 자산을 게임 제작용으로 미러링한
[github.com/zuujis-cc0](https://github.com/zuujis-cc0) 저장소에서 가져왔습니다.

| GitHub 저장소 (zuujis-cc0) | 원본 에셋 | 사용한 파일 |
| --- | --- | --- |
| `opengameart-2d-art` | Japanese style simple backgrounds | `temple_0.png`(토리이), `sakura_tree_0.png`(벚꽃), `bamboo_3.png`(대나무) |
| `opengameart-2d-art` | My random Japanese pixel art | `tower_1/tower.png`(탑) |
| `opengameart-2d-art` | Burning background | `burningbg.png`(화염) |
| `opengameart-2d-art-2` | Pixel art firey crimson moon | `crimson_moon_meteor_0.png`(혈월) |
| `opengameart-2d-art-8` | Background Nightsky | `nightsky.png`(별밤) |
| `opengameart-2d-art-8` | Background Clouds And Mountains Parallax | `Background01/02`, `BackgroundMountain_01/Muntain02`, `Cloud01/02` |
| `opengameart-2d-art-8` | Full Moon | `moon_3.png`(달) |
| `opengameart-2d-art-8` | Mountains and trees parallax background detail | `mountainsfardetail_0.png`(원경 산맥) |
| `opengameart-2d-art-19` | Forest - Backgrounds | `1.png`~`4.png`(숲 원경) |
| `opengameart-2d-art-20` | Pixel-Art Backgrounds | `Fog_Soft_256x150.png`(안개) |
| `opengameart-2d-art-22` | Rocky Night | `skyBG.png`(별) |
| `opengameart-2d-art-22` | Nicesky | `nicesky_0.png`(구름 하늘) |
| `opengameart-2d-art-22` | Sky Tiles | `sky_3.png`(산 능선) |
| `opengameart-2d-art-22` | Dark winter background | `ingame_0.png`(겨울 나무) |
| `opengameart-2d-art-22` | Winter Tileset [16x16] | `snowy_tileset_zaph_0.png`(설원 지면) |
| `opengameart-2d-art-23` | Lava tileset | `lava tiles.png`(용암 지면) |
| `opengameart-2d-art-24` | Perfectly Seamless Night Sky | `Starbasesnow.png`(성운) |
| `opengameart-2d-art-24` | Pixel Art Backgrounds! "Mountain" and "Forest" | `bg_bg1_0.png`(밤 능선) |
| `opengameart-2d-art-25` | Sunset Temple Tiles | `SunsetTempleBackground.png`, `TempleTIles.png`(사찰 지붕·기둥·현수막·나무) |
| `opengameart-2d-art-26` | Parallax Mountain Background | `ground.png`(지면), `clouds.png`(구름) |

무대별 사용 예:
- 1장 밤구름 능선 = nightsky + px_bg1 능선 + forest + 토리이 + 소나무
- 2장 단풍산 = Sunset Temple 배경 + forestbg(단풍) + 벚꽃 + 토리이
- 3장 월하 성곽 = nightsky + sky_3 + bcm 산 + 탑·사찰
- 4장 불타는 요새 = bcm_bg02 + mtn_far + 용암·화염 + 탑·토리이
- 5장 천공 신전 = nicesky + mtn_far + Sunset Temple 사찰 + 구름바다
- 6장 안개 폐사원 = nicesky(안개 팔레트) + forestbg 3·4 + 대나무 + 기울어진 토리이
- 7장 혈매 계곡 = Starbasesnow + crimson_moon + Sunset Temple 배경 + 벚꽃(혈홍)
- 8장 뇌운 설산 = nightsky + mtn_far + forestbg 1 + 겨울 나무 + snowy_tiles
- 9장 무간 지옥문 = bcm_bg02 + mtn_far + burningbg + lava + 대형 토리이
- 10장 천마 신궁 = Starbasesnow + sky_3 + Sunset Temple + 탑·사찰

## 5. 스테이지 BGM — OpenGameArt **CC0 1.0** (GitHub 미러 `zuujis-cc0`)

원본은 OpenGameArt의 CC0 음원을 미러링한 `zuujis-cc0/opengameart-music-*` 저장소에서 받았고,
`ffmpeg`로 **64 kbps 모노 MP3**로 변환해 용량을 줄였습니다(`bgm/stage_01.mp3` ~ `stage_10.mp3`).

| 무대 | 파일 | 곡 | GitHub | OpenGameArt |
| --- | --- | --- | --- | --- |
| 1장 밤구름 능선 | `bgm/stage_01.mp3` | Asianoriental1 | [opengameart-music-77](https://github.com/zuujis-cc0/opengameart-music-77/tree/main/asianoriental1) | <https://opengameart.org/content/asianoriental1> |
| 2장 단풍산 | `bgm/stage_02.mp3` | Orient 5 | [opengameart-music-39](https://github.com/zuujis-cc0/opengameart-music-39/tree/main/orient-5) | <https://opengameart.org/content/orient-5> |
| 3장 월하 성곽 | `bgm/stage_03.mp3` | Dark Shrine Loop | [opengameart-music-80](https://github.com/zuujis-cc0/opengameart-music-80/tree/main/dark-shrine-loop) | <https://opengameart.org/content/dark-shrine-loop> |
| 4장 불타는 요새 | `bgm/stage_04.mp3` | Lava Dungeon Battle | [opengameart-music-19](https://github.com/zuujis-cc0/opengameart-music-19/tree/main/lava-dungeon-battle) | <https://opengameart.org/content/lava-dungeon-battle> |
| 5장 천공 신전 | `bgm/stage_05.mp3` | Shrine | [opengameart-music-81](https://github.com/zuujis-cc0/opengameart-music-81/tree/main/shrine) | <https://opengameart.org/content/shrine> |
| 6장 안개 폐사원 | `bgm/stage_06.mp3` | Oriental Somber | [opengameart-music-39](https://github.com/zuujis-cc0/opengameart-music-39/tree/main/oriental-somber) | <https://opengameart.org/content/oriental-somber> |
| 7장 혈매 계곡 | `bgm/stage_07.mp3` | Red Moon | [opengameart-music-40](https://github.com/zuujis-cc0/opengameart-music-40/tree/main/red-moon) | <https://opengameart.org/content/red-moon> |
| 8장 뇌운 설산 | `bgm/stage_08.mp3` | Snow Stage | [opengameart-music-8](https://github.com/zuujis-cc0/opengameart-music-8/tree/main/snow-stage) | <https://opengameart.org/content/snow-stage> |
| 9장 무간 지옥문 | `bgm/stage_09.mp3` | Boss_Koto | [opengameart-music-2](https://github.com/zuujis-cc0/opengameart-music-2/tree/main/bosskoto) | <https://opengameart.org/content/bosskoto> |
| 10장 천마 신궁 | `bgm/stage_10.mp3` | The Final Battle | [opengameart-music-76](https://github.com/zuujis-cc0/opengameart-music-76/tree/main/the-final-battle) | <https://opengameart.org/content/the-final-battle> |

- 라이선스: 모두 **CC0 1.0 Universal** (퍼블릭 도메인). 재생은 `<audio>` 태그(루프) 기반이며
  HUD·로비의 🎵 버튼으로 켜고 끌 수 있습니다.
- 변환: OGG/MP3 원본 → 44.1kHz 모노, 64 kbps MP3 (`libmp3lame`).

---

# v6 추가분 (오락실 아케이드 캐릭터 선택창 · 초상화 아틀라스)

## 6. 캐릭터 초상화 아틀라스 — 자체 제작(오리지널 생성 이미지)

`sprites/portraits_atlas.png` — 10인의 무사(연화 · 청풍 · 흑영 · 화련 · 백설 · 뇌전 · 금강 · 월하 · 독고 · 천성)의
오락실 아케이드 풍 일러스트 초상화. 이 미니앱을 위해 새로 만든 오리지널 이미지입니다
(외부 게임·캐릭터 IP 사용 없음, 외부 CC0 에셋 아님).
- 구성: 5열 × 2행, 칸당 420×560, 전체 2100×1120 PNG 1장 (파일 수 한도 유지용 아틀라스)
- 캐릭터 선택창 카드에서 `background-position`으로 해당 칸만 잘라 표시합니다.
- 우측 상단 미니 미리보기는 기존 인게임 비트맵 스프라이트(`sprites/hero_XX_a.png`)를 그대로 사용합니다.

---

# v7 추가분 (전체 최적화 · 프리미엄 CC0 이펙트 아틀라스 · 2026-12-19)

## 6. 프리미엄 이펙트 아틀라스 — open-RPGFXS **CC0 1.0** (L99 시트) + Zuujis **CC0 1.0**
기존 `fx/*.png` 26장(소형 L01 시트)을 삭제하고, **고강도(L99, 384×384 프레임) 시트**에서 활성
프레임만 추려 2장의 WebP 아틀라스로 다시 패킹했습니다. 파일 수 26 → 2, 요청 26 → 2.

- `fx/fx_atlas_a.webp` (2048×1920) · `fx/fx_atlas_b.webp` (2048×1772) — RGBA WebP(q85)
- https://github.com/vetyj2/open-RPGFXS (CC0 1.0) — 사용 원본 `spritesheets/`:

| 아틀라스 시트 | 원본 코드 | 이름 |
| --- | --- | --- |
| `magic_yeonhwa` … `magic_cheonseong` (10색) | ORFX-09-002-05 | 마법진 (10인 캐릭터 컬러로 휘도 재매핑) |
| `purify_gold` / `purify_pink` / `purify_star` | ORFX-09-003-05 | 빛 · 정화 파동 |
| `shield_gold` | ORFX-07-003-05 | 보호 · 다중 실드 파동 |
| `shadow_in` / `spirit_pink` | ORFX-09-001-05 | 그림자 · 안쪽 수렴 |
| `shockwave` | ORFX-09-004-05 | 충격파 |
| `slash_sharp` | ORFX-03-004-05 | 기본 날카로운 겹호 |
| `slash_cluster` | ORFX-03-005-05 | 앞섬·지연 군집 |
| `wind_spiral` | ORFX-06-001-05 | 바람 · 수렴 나선 |
| `slash_shadow` | ORFX-03-003-05 | 검격 · 그림자·어둠 |
| `slash_fire` | ORFX-03-002-05 | 검격 · 불 |
| `fireball` / `ignite` / `explosion` | ORFX-04-001-05 / 04-008-05 / 04-004-05 | 파이어볼 / 이그나이트 / 폭발 |
| `ice_shatter` / `ice_slash` | ORFX-04-005-05 / 03-011-05 | 얼음 파쇄 / 얼음 · 얕은 곡선 베기 |
| `bolt_short` / `bolt_arc` / `sky_thunder` / `plasma_beam` | ORFX-04-007-05 / 04-009-05 / 04-013-05 / 04-012-05 | 번개·낙뢰·플라즈마 (금빛 뇌전 팔레트) |
| `beam_cyan` / `beam_fire` / `beam_poison` / `beam_star` | ORFX-09-005-05 | 마력 · 연속 에너지 기둥 (4색) |
| `blunt_smash` / `blunt_hit` | ORFX-02-002-05 / 02-001-05 | 방향성 강타 / 둔격 |
| `poison_gas` / `poison_bloom` / `mist_plume` | ORFX-09-006-05 / 08-001-00 / 06-004-05 | 독가스 / 독가스 원형 / 안개(독 녹색) |
| `thin_slash` | ORFX-03-001-05 | 얇은 곡선 검격 |

- https://github.com/zuujis-cc0/free-game-assets-effects (CC0 1.0) — 픽셀 시트 5종:

| 아틀라스 시트 | 원본 |
| --- | --- |
| `moon_seal`, `star_burst`, `fairy_sparkles`, `hex_shield` | `magic/moon_seal`, `magic/star_burst`, `magic/fairy_sparkles`, `magic/hex_shield` |
| `hit_sparks` | `impacts/hit_sparks` |

### 가공 내용
- 원본 L99 시트(2688×2688 안팎)에서 알파 커버리지를 측정해 빈 선행·후행 프레임을 제거하고,
  10~16프레임으로 균등 샘플링 → 프레임을 96~160px로 다운스케일(LANCZOS, 프리멀티플라이드) →
  아틀라스 2장(1, 2)에 패킹 → WebP q85로 인코딩했습니다.
- 캐릭터 구분이 필요한 시트(마법진 10색, 정화 파동 3색, 뇌전 금빛, 빔 4색, 독안개, 실드 등)는
  휘도 램프(어두운 톤 → 캐릭터 색 → 흰색)로 재매핑했습니다.
- 두 팩 모두 CC0(퍼블릭 도메인)이라 상업적 이용·수정·재배포에 제약이 없고 출처 표기는 의무가
  아니지만, 제작자에게 감사의 뜻으로 여기에 남깁니다.

## 7. 이미지 자산 WebP 재인코딩 (화질 유지 · 용량 절감)
- `sprites/portraits_atlas.webp` — v6 초상화 아틀라스와 같은 그림(2100×1120)을 WebP q90으로 재인코딩
  (4,580,604 → 741,608 바이트, PSNR 37.4dB). `sprites/portraits_atlas.png`는 삭제.
- `sprites/bg_sky.webp`, `sprites/bg_far.webp`, `sprites/bg_near.webp`, `sprites/boss_*.webp`,
  `sprites/hero_*.webp`, `sprites/foe_*.webp` — 픽셀 아트 원본을 **무손실 WebP(lossless)** 로 재인코딩
  (보이는 픽셀·알파 완전 동일). 대응 `*.png`는 삭제.
- 결과: 업로드 대상 파일 80개 → **57개**(index.html 1 + bgm 10 + sprites 44 + fx 2), 초기 로딩 자산
  11.03MB → **5.27MB** (-52%).
