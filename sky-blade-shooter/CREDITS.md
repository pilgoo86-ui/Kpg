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

---

# v8 추가분 (수라 탄막 심층 최적화 · 1~10장 전용 맵 · 보스 2형태 파손 연출 · 스토리 시스템 · 2026-12-19)

## 8. 1장~10장 전용 챕터 맵 배경 — 자체 생성 아트 (AI 이미지 생성 · `images` 도구)
- 기존 `sprites/bg_sky.webp` · `bg_far.webp` · `bg_near.webp`(CC0 OpenGameArt 아틀라스, v5~v7)를 삭제하고,
  각 장 테마에 맞춘 **전용 고해상도 일러스트 10장 + 전경 실루엣 10장**으로 교체했습니다.
- `sprites/map_01.webp` … `map_10.webp` — 1344×756 RGB WebP(q82). 제1장 밤구름 능선, 제2장 단풍산,
  제3장 월하 성곽, 제4장 불타는 요새, 제5장 천공 신전, 제6장 안개 폐사원, 제7장 혈매 계곡,
  제8장 뇌운 설산, 제9장 무간 지옥문, 제10장 천마 신궁 — 각 장의 배경·보스 설정에 맞춰 새로 생성한
  원본 일러스트입니다(외부 게임·캐릭터 IP, 기존 작품 모사 없음).
- `sprites/fg_01.webp` … `fg_10.webp` — 각 장 전경 실루엣(흰 배경 → 알파 키잉, RGBA WebP). 원경 일러스트와
  함께 **다중 패럴랙스**(원경 13px/s · 안개 34px/s · 전경 58px/s, 미러 타일로 가로 심리스)로 스크롤됩니다.
- 런타임에 스테이지 진입 시 1회 오프스크린 캔버스로 베이킹(현재 렌더 스케일)한 뒤 프레임마다 1:1 블릿만 수행합니다.

## 9. 보스 제2형태(폭주) 파손 비주얼 — 런타임 절차 생성 (추가 파일 없음)
- 보스 스프라이트(1~5는 `boss_N_2`, 6~10은 `boss_N` 2프레임 시트의 2형태 절반)를 1회 오프스크린에 구워
  `source-atop`으로 그을음·폭주 색조·균열·가장자리 파손을 새긴 `full` 캔버스와 균열 자체발광용 `glow`
  캔버스를 캐시합니다. 전환 순간 충격파 시트 + 파편 파티클 + 화면 플래시, 상시 진동·전기가 아크·연기/불꽃.
- 추가 이미지 파일 없이 기존 보스 스프라이트만 사용합니다.

## 10. 스토리 (자체 창작 텍스트)
- 1장~10장 도입 줄거리 · 보스 조우 대화(무사 10인 × 10장 반응 대사 포함) · 격파 후 후일담 ·
  제10장 최종 보스 격파 시 선택한 무사 10인 각자의 엔딩 에필로그 — 모두 이 게임을 위해 새로 쓴 창작 텍스트입니다.
- 로비 `📜 스토리` 열람실에서 전 10장 스토리와 보스 설정, 보스 조우 대사, 10인 엔딩을 언제든 읽을 수 있습니다.

## 11. 최적화 요약 (v8)
- 탄환 스프라이트 2x(디자인 1단위 = 2px) 베이킹 + 바늘탄 22×7 직사각 분리, 화면 밖 탄환 조기 제거/컬링.
- 고정 풀 유지(적탄 900 · 파티클 420 풀/최대 340 활성), VFX 대형 레이어 크기 상한(184), CSS 정적 비네트(전체 화면 블릿 제거).
- 동적 렌더 스케일: 지속 프레임 초과 시 백버퍼 2 → 1.75 → 1.5 → 1.25 자동 하향, 안정 시 복귀(모바일 고DPI 필레이트 보호).
- 측정: `tmp/sky_deep_bench.py` (전 `tmp/sky_deep_opt/perf_before.json` · 후 `tmp/sky_deep_opt/perf_after.json`) · 검증 `tmp/sky_deep_verify.py`.

---

# v9 추가분 (1~10장 스토리 일러스트 CG · 챕터별 잡몹 · 초상화 일치 무사 스프라이트 · 2026-12-19)

## 12. 1장~10장 스토리 CG 아틀라스 — 자체 생성 아트 (AI 이미지 생성 · `images` 도구)
- 각 장의 도입·보스 조우·후일담·엔딩에 어울리는 **핵심 스토리 장면 일러스트 10종**을 동양 판타지·수묵무협
  화풍(수묵 붓질 + 발광 채색, 16:9 와이드)으로 새로 생성했습니다(외부 게임·캐릭터 IP, 기존 작품 모사 없음).
- `sprites/story_cg_a.webp` (4000×450, 제1~5장) · `sprites/story_cg_b.webp` (4000×450, 제6~10장)
  — 5열 × 1행 아틀라스, 칸당 800×450 (16:9) RGB WebP(q84). 파일 2장으로 10장을 모두 담았습니다.
  - a: ① 밤구름 능선의 강철 거북선 ② 단풍산의 텐구 대장 ③ 월하 성곽의 화염 귀무사 ④ 불타는 요새의 빙룡
    ⑤ 천공 신전의 여섯 팔 아수라
  - b: ⑥ 안개 폐사원의 무명 노승 ⑦ 혈매 계곡의 혈매 검귀 ⑧ 뇌운 설산의 백뢰 설랑 ⑨ 무간 지옥문의 염라대왕
    ⑩ 천마 신궁의 태고마제
- 인게임: 장 도입·보스 조우 대화·격파 후 후일담·제10장 엔딩(무사별 에필로그) 때 16:9 와이드 프레임으로
  표시하고, 보스 대화에서는 초상화(`portraits_atlas.webp`)·보스 아트와 겹쳐 배치했습니다.
- `📜 스토리` 열람실: 각 장 탭 상단에 해당 장 CG를 크게 표시합니다.
- 최적화: 부팅/전투 시작을 막지 않도록 `loadPromise`에 넣지 않고 첫 화면 뒤 유휴 시간(`requestIdleCallback`)에
  지연 프리페치하며, 전투 중에는 DOM 배경으로만 존재해 캔버스 렌더 부하가 없습니다.

## 13. 챕터별 잡몹 아틀라스 — 자체 생성 아트 (AI 이미지 생성 · `images` 도구 + 알파 키잉)
- 기존 `foe_1..5.webp` 5종을 삭제하고, **10개 장 각각의 테마에 맞는 전용 몬스터 2종씩 총 20종**을 새로 생성해
  `sprites/foes_atlas.webp` (1280×896 RGBA WebP q88, 5열×4행, 칸당 256×224) 1장으로 묶었습니다.
- 각 장 `[장×2+0]` = 소형(종류 1·4), `[장×2+1]` = 대형(종류 2·3·5)으로 `spawnFoe`/`drawFoe`가
  `G.stage`에 따라 다른 몬스터를 그립니다(보스 러시 포함). 흰 배경 → 알파 키잉 + 디프린지 처리.
  - 1장 밤구름 능선: 구름 도깨비불 · 녹슨 철갑 거북 병기 / 2장 단풍산: 홍엽 요괴 · 텐구 창병
  - 3장 월하 성곽: 월하 청등령 · 화염 귀무사 / 4장 불타는 요새: 불티 임프 · 서리 비룡
  - 5장 천공 신전: 천공 구름새 · 황금 신전 수호자 / 6장 안개 폐사원: 부적 망령 · 염주 승려
  - 7장 혈매 계곡: 혈매 꽃정령 · 혈매 검귀 / 8장 뇌운 설산: 뇌전 구슬 · 백뢰 설랑
  - 9장 무간 지옥문: 화염 해골 · 사슬 옥졸 / 10장 천마 신궁: 자흑 박쥐 · 흑염 마기사

## 14. 무사 10인 비행 스프라이트 재제작 — 초상화 일치 (AI 이미지 생성 · `images --edit`)
- `sprites/portraits_atlas.webp`의 무사 10인(연화·청풍·흑영·화련·백설·뇌전·금강·월하·독고·천성) 초상화를
  직접 참고(`--edit`)해 복장·머리색·장식·무기·분위기를 그대로 이은 **비행 스프라이트 2프레임**을 새로 제작했습니다.
- `sprites/hero_01_a.webp` … `hero_10_b.webp` — 20장, 칸당 240×208 RGBA WebP(q90), 흰 배경 알파 키잉.
  로비 카드 우측 상단 미리보기·퀵 스트립·도감·인게임 비행 캐릭터가 모두 새 디자인을 사용합니다(파일 수 동일).

## 15. 최적화·용량 요약 (v9)
- 업로드 대상 파일: 74개 → **72개** (foe_1~5 5장 삭제, story_cg_a/b · foes_atlas 3장 추가, hero 20장 교체).
- 업로드 대상 총 용량: **15.53MB** (한도 30MB 이하).
- 스토리 CG 2장(약 0.95MB)은 부팅 후 유휴 프리페치 · 전투 중 렌더 코드 경로 없음, 잡몹 20종은 아틀라스 1장
  (약 0.41MB)으로 통합해 드로우콜/요청 수를 줄였습니다.
- 검증: `tmp/sky_v9_verify.py` (헤드리스 Chromium 데스크톱 1280×800 · 모바일 390×844@2x, 10장 CG 로드·열람실 탭 전환·
  챕터별 잡몹 매핑·수라 전투 FPS) · 스크린샷 `downloads/sky_blade_story_cg.png` · `downloads/sky_blade_story_archive.png`
  · `downloads/sky_blade_hero_match.png`.

---

# v10 추가분 (무사 10인 기본 탄환 스프라이트 · 차지 충전 1.0초 · 2026-12-19)

## 16. 무사 10인 전용 기본 탄환 아틀라스 — 자체 생성 아트 (AI 이미지 생성 9종 + 절차 생성 1종)
- 기존에는 기본탄을 코드로 그린 도형(부적 사각형·초승달 stroke·수리검 4각·구슬 등)으로만 표현했는데,
  무사마다 컨셉에 맞는 **2D 비트맵 탄환 10종**으로 전면 교체했습니다.
- `sprites/hero_bullets_atlas.webp` — **5열×2행 · 셀 128×128 · 640×256 RGBA WebP(q88, 49KB) 1장**으로 10종을 묶었습니다
  (파일 수·요청 최소화).
  - 01 연화 붉은·금빛 퇴마 부적 02 청풍 푸른 초승달 검기 03 흑영 보라·은빛 사방 수리검 04 화련 화염 포탄
    05 백설 청백 얼음 송곳 06 뇌전 황금 뇌전 화살 07 금강 금빛 회전 염주 08 월하 분홍·자줏빛 여우불
    09 독고 취록색 독침 10 천성 황금·하늘빛 성광 화살
  - 01~09는 이 게임을 위해 AI 이미지 생성으로 새로 만든 오리지널 아트(흰 배경 → 알파 키잉·디프린지),
    10 천성의 성광 화살은 생성 크레딧 소진으로 **런타임과 같은 스타일 규칙(굵은 잉크 외곽선 + 금빛/하늘빛 발광)에
    맞춰 캔버스/PIL로 직접 그린 원본**입니다. 외부 게임·캐릭터 IP, 기존 작품 모사 없음.

## 17. 탄환 렌더링 — 회전·자전 + 아틀라스 베이킹
- 부팅 때 아틀라스를 **원본(128px)과 밉(40px) 두 장의 오프스크린 캔버스로 1회 베이킹**해, 프레임마다 WebP를
  다시 디코드/스케일하지 않고 `drawImage`만 수행합니다(그리기 픽셀 크기 기준으로 원본/밉 자동 선택).
- 탄환은 진행 방향(`atan2(vy, vx)`, 발사·유도 시 캐시)으로 회전하고, 수리검(흑영)·염주(금강)는 자전합니다.
- `shadowBlur`·필터·오프스크린 패스 없음. 탄환 1발당 setTransform 1회 + drawImage 1회(차지탄만 뒤에 가산 발광 1장).
- 90발 동시 렌더 마이크로 측정: 0.09→0.14ms/프레임(모바일 2x), 실제 전투 FPS 변화 없음.

## 18. 차지 충전 25% 완화
- `CHARGE_TIME` 0.75초 → **1.00초**(충전 속도 ×0.75). 반응(40%) 기준·발사 방식·한 손 드래그·차지 버튼·Shift
  동작은 그대로이며, 완충까지 60프레임(1/60s 기준)으로 검증했습니다.

## 19. 검증 (v10)
- 헤드리스 Chromium: 모바일 390×844@2x · 데스크톱 1280×800 — 콘솔 에러 0, 가로 오버플로 0,
  로비 카드 10 · 빠른 선택 10 · 도감 10 정상, 실제 포인터 드래그 0.43초=43% / 1.11초=100%(READY) → 떼면 차지샷 1발,
  짧은 탭은 오발 없음.
- 수라 FPS: 모바일 58.1~59.7 · 데스크톱 59.0~59.9 (동일 조건 교체 전 58.2~59.0과 동일).
- 업로드 대상 73개(70→73, CREDITS.md 제외) · 총 16.4MB (한도 80개·30MB 이하).
- 확인 시트: `downloads/sky_blade_hero_bullets.png` (10인 인게임 · 데스크톱 · 교체 전 비교) ·
  스크립트 `tmp/sky_hb_atlas.py` · `tmp/sky_hb_verify.py` · `tmp/sky_hb_smoke.py` · `tmp/sky_hb_perf.py`

---

# v11 추가분 (몬스터 역동성 · 비오의 전면 연출 · 전 보스 10종 2페이즈 각성 아트 · 기본탄 데미지 상향 · 2026-12-19)

## 20. 신규 CC0 VFX 아틀라스 — `fx/fx_atlas_c.webp` (2048×4900 RGBA WebP q86 · 506KB)
기존 아틀라스 2장(a·b)에 더해, 비오의 연쇄 폭발·보스 폭주 루프·전환 연출용 고화질 시트 25종을
GitHub **CC0 1.0** 팩 2곳에서 추가로 가져와 아틀라스 1장으로 패킹했습니다.

- https://github.com/vetyj2/open-RPGFXS (**CC0 1.0**, L99 384×384 시트 · `spritesheets/*-05`):

| 아틀라스 시트 | 원본 코드 | 이름 |
| --- | --- | --- |
| `storm_cloud` | ORFX-06-005-05 | 먹구름 · 연속 낙뢰 |
| `ice_burst` | ORFX-04-015-05 | 얼음 · 직선 충격과 운동량 파쇄 복합 |
| `fire_orb2` | ORFX-04-002-05 | 파이어볼 · ACDF · 강도 보완 |
| `bolt_charge` | ORFX-01-005-05 | 전기볼 · 오른쪽 연속 돌격 |
| `smoke_rise` | ORFX-06-006-05 | 연기 · 높은 상승 후 느슨한 발산 |

- https://github.com/zuujis-cc0/free-game-assets-effects (**CC0 1.0**, 픽셀 시트):

| 아틀라스 시트 | 원본 | 아틀라스 시트 | 원본 |
| --- | --- | --- | --- |
| `fiery_bloom` | `explosions/fiery_bloom` | `crystal_deton` | `explosions/crystal_detonation` |
| `large_fireball` | `explosions/large_fireball` | `mushroom_cloud` | `explosions/mushroom_cloud` |
| `chain_arc` | `lightning/chain_arc` | `bolt_blue` | `lightning/forked_bolt_blue` |
| `bolt_purple` | `lightning/forked_bolt_purple` | `static_cage` | `lightning/static_cage` |
| `crescent_slash` | `impacts/crescent_slash` | `heavy_stomp` | `impacts/heavy_stomp` |
| `energy_ring` | `sci_fi/energy_ring` | `plasma_burst` | `sci_fi/plasma_burst` |
| `warp_jump` | `sci_fi/warp_jump` | `reactor_burst` | `sci_fi/reactor_overload` |
| `teleport_gate` | `magic/teleport_gate` | `healing_cross` | `magic/healing_crosses` |
| `ice_ground` | `elements/ice_spikes` | `slime_splat` | `splatters/slime_splat_green` |
| `smoke_ring` | `smoke/smoke_ring` | `ember_whirl` | `elements/ember_whirl` |

- 가공: L99 시트는 알파 커버리지를 측정해 빈 선행·후행 프레임을 제거하고 12~16프레임으로 균등 샘플링 후
  프리멀티플라이드 LANCZOS로 96~176px 다운스케일. zuujis 픽셀 시트는 NEAREST 정수배(2×) 확대.
  `tmp/sky_v11_fx_atlas.py`로 패킹, 부팅 후 첫 출격 때 오프스크린 캔버스로 1회 베이킹(기존 `ensureFxReady`).
- 두 팩 모두 CC0(퍼블릭 도메인)이라 제약 없이 사용 가능하며, 감사의 뜻으로 출처를 남깁니다.

## 21. 전 보스 10종 제2형태(각성·폭주) 전용 아트 — `sprites/boss_p2_atlas.webp`
- **자체 제작(오리지널 AI 이미지 생성)** — 기존 1형태 스프라이트(`boss_1_1`~`boss_5_1`, `boss_6`~`boss_10`의 1프레임)를
  `images --edit`로 **격노·각성·파손·폭주 형태**로 리디자인해 새로 만든 원본 이미지입니다(외부 게임·캐릭터 IP, 기존 작품 모사 없음).
- 5열×2행 · 셀 416×352 (2080×704 RGBA WebP q88 · 약 560KB) 1장으로 패킹. 흰 배경 → 가장자리 플러드필 알파 키잉 + 디프린지 + LANCZOS 리샘플.
  - 1 강철 거북선(장갑이 갈라진 용융 핵·푸른 유령화염·찢긴 돛) 2 요괴 텐구 대장(네 날개·불타는 부채·격앙된 백발)
  - 3 화염 귀무사(부서진 갑주·흑요 몸통·거대 화염도) 4 빙룡(깨진 서리 갑주·얼음 가시·거대 얼음 날개)
  - 5 마왕 아수라(여섯 팔·흑자색 마염 검·폭주 광륜) 6 무명 노승(금록 광륜·유령 손·염주 화염 고리·부적)
  - 7 혈매 검귀(혈적 거대 검·흑홍 갑주·혈매화 폭풍) 8 백뢰 설랑(뇌전 갈기·번개 뿔·뇌운과 뇌격)
  - 9 염라대왕(불타는 관·용융 눈·화염 사슬·심판 장부) 10 태고마제(흑자색 마염 날개·심연 핵·폭주 오라)
- 기존 제2형태 파일 정리: 색조만 바꿔 심심했던 `sprites/boss_1_2.webp` ~ `boss_5_2.webp` 5장은 삭제했고,
  `boss_6.webp`~`boss_10.webp`(2프레임 시트)는 **1형태 전용**으로만 사용합니다(2형태는 전부 `boss_p2_atlas.webp`).
- 2페이즈 전환 연출: 화면 암전 + 경고 배너 + 장갑 파열 파편 + 보스별 폭주 속성 CC0 시트 연쇄(`BOSS_P2_BURST`) +
  충격파·에너지 링 + 화면 플래시 + 카메라 쉐이크. 상시 연출: `BOSS_P2_LOOP` 오라 루프(2프레임 간격 블릿) +
  각성 아트(호흡 부유) + 간헐 폭주 아크 + 광폭 부유 궤적.

## 22. 몬스터 역동성 — 런타임 절차 모션(추가 이미지 파일 없음)
기존 `foes_atlas.webp` 20종을 그대로 쓰면서, 종류별 모션 프로파일(`FOE_MOTION`)로 살아 움직이게 했습니다.
- **다프레임 절차 모션**: 호흡(squash & stretch, 5~8%) · 날갯짓(kind 4 급상승·하강 물결 궤적 + 수직 스케일 ±18%) ·
  좌우 기울기(sway 3~10°) · 상하 부유 · 등장 스케일 인(0.30초) · 중형·중장갑 등장 소환 광.
- **공격 전조**: 발사 0.45초 전부터 움츠림 + 주황색 오라가 차오르고, 중장갑(kind 5)은 `energy_ring` 경고 링.
  발사 순간 반동 늘어남(recoil) + 찌그러짐, 맞으면 전조가 흔들립니다.
- **피격 반응**: 0.045초 히트스톱(미세 진동) + 백색 플래시 + 스프라이트 찌그러짐 + 넉백(종류별 26~150).
- **격파 분열**: `foes_atlas`에서 몬스터 조각을 잘라내 회전·중력·페이드로 튀기는 파편(frags, 풀링 30).
- **잔상 트레일**: 돌진형(kind 4)이 지나간 자리에 반투명 잔상(풀링 20).
- **이동 궤적**: kind 3 완만한 8자 부유, kind 4 물결 돌진, kind 5 느린 발구름, kind 1·2 기존 상현/직선 유지.

## 23. 비오의(飛奧義) 전면 연출 개편
- 캐릭터별 1회 베이킹한 **배경 합성 캔버스**(암전 60% + 캐릭터 컬러 라디얼 잔광 + 방사 집중선)를 풀스크린 블릿 1회로 깔고(발동 1.2초),
  **대형 컷인 배너**(사선 밴드 + 초상화 클립 + 한자 비오의 명칭 + 한글 스킬명, `bakeUltCut`)가 좌→중앙→우로 관통합니다.
- 발동 순간 캐릭터 컨셉별 **CC0 연쇄 폭발 체인**(`spawnUltChain` — 신규 `fx_atlas_c` 시트 + 기존 시트)에 이어
  0.16/0.44/0.76초 3비트 타격(`ultBeatFx`: 충격파 링 + 섬광 + 캐릭터 원소 타격)과 카메라 쉐이크(발동 24, 비트 11~16)가 들어갑니다.
  - 연화 정화 광·치유 십자 / 청풍 초승달 검기·참격 군집 / 흑영 워프·그림자 참격·**분신 실루엣 3체 난무** /
    화련 대형 화구·화염 개화·버섯 폭발 / 백설 얼음 파쇄·결정 폭발·빙결 가시 / 뇌전 폭풍 구름·뇌격·연쇄 방전 /
    금강 대지 강타·에너지 링 / 월하 텔레포트 게이트·영혼 링·여우불 / 독고 독 구름·독 분출·독점액 /
    천성 성광 폭발·플라즈마·성광 기둥.
- 기존 `spawnSkillVfx`·`drawNova`·`drawBeamStyled`·`drawStrike` 레이어는 유지하고, 그 위에 겹칩니다.

## 24. 기본 탄환 데미지 상향 (사용자 추가 요청 "캐릭터마다 탄환 기본데미지 올려줘")
- 전 10인 기본탄 `shot.dmg`을 **+45~50%** 일괄 상향하고, 파워업 1/2/3단계에 기본탄 데미지 배율
  **×1.00 / ×1.18 / ×1.40** (`POWER_DMG_MUL`)을 새로 적용했습니다(연사·확산 등 기존 `levels`·`rate` 개성과
  쉬움~수라 4단계 난이도 프로파일은 그대로).

| 무사 | 변경 전 | 변경 후(+%) | 1단계 | 2단계 | 3단계 |
| --- | --- | --- | --- | --- | --- |
| 연화 | 3.4 | 5.0 (+47.1%) | 5.0 | 5.90 | 7.00 |
| 청풍 | 4.4 | 6.4 (+45.5%) | 6.4 | 7.55 | 8.96 |
| 흑영 | 2.6 | 3.9 (+50.0%) | 3.9 | 4.60 | 5.46 |
| 화련 | 7.4 | 10.8 (+45.9%) | 10.8 | 12.74 | 15.12 |
| 백설 | 2.4 | 3.6 (+50.0%) | 3.6 | 4.25 | 5.04 |
| 뇌전 | 3.9 | 5.8 (+48.7%) | 5.8 | 6.84 | 8.12 |
| 금강 | 8.6 | 12.5 (+45.3%) | 12.5 | 14.75 | 17.50 |
| 월하 | 3.0 | 4.5 (+50.0%) | 4.5 | 5.31 | 6.30 |
| 독고 | 3.7 | 5.5 (+48.6%) | 5.5 | 6.49 | 7.70 |
| 천성 | 4.1 | 6.0 (+46.3%) | 6.0 | 7.08 | 8.40 |

## 25. 최적화 요약 (v11)
- 비오의 배경 3-pass(fillRect + 가법 글로우 + 회전 집중선) → 캐릭터별 1장 합성 캔버스 **1-pass 블릿**으로 통합(LRU 2장 캐시).
- 연쇄 폭발 인스턴스 수·크기 축소(`fxInst` 크기 상한 184 유지), 비오의 비트 타격 3회·소형화, 배경 암전 시간 1.2초 제한.
- 보스 제2형태 오라 루프 2프레임 간격 블릿(170px)·자체발광 풀아트 블릿 제거.
- 몬스터 파편·잔상·전조 링·등장 광 경량화(풀 상한 30/20, kind 5 전조 링만, 중형 이상 등장 광).
- 검증(헤드리스 Chromium, 수라 10장 보스 2형태 + 20기 몬스터 + 2.4초마다 비오의 8초 측정):
  데스크톱 1280×800 56.0~56.9fps · 모바일 390×844@2x 57.1~57.6fps · 고정 SS2 콜드 55.7fps · 콘솔 에러 0 · 오버플로 0.
- 업로드 대상 **70파일 · 16.53MB** (한도 80파일·30MB 이하).
- 확인 시트: `downloads/sky_blade_vfx_boss2_1.png`(보스 10종 2페이즈 전후) · `sky_blade_vfx_boss2_2.png`(10인 비오의) ·
  `sky_blade_vfx_boss2_3.png`(몬스터 모션·전조·피격·분열). 스크립트 `tmp/sky_v11_*.py`.

---

# v12 추가분 (10인 비오의 고해상도 아트 전면 교체 · 차지샷 소환수·탄막 개편 · 2026-12-19)

사용자 피드백 "필살기 이미지가 맘에안들어" + 추가 지시(오락실 슈팅 참고 영상 "차지랑 필살기 변경해줘 · 저작권 걸리면 안돼 · 깃허브 활용해")에 따른 개편입니다.
참고 영상은 **연출 구조(횡단 대공세 · 컷인 · 비오의 문법)만 참고**했고, 특정 게임·작품의 스프라이트·캐릭터·명칭·에셋은 일절 사용하지 않았습니다.
새 아트는 전부 이 게임을 위해 새로 생성한 **오리지널 아트**이고, VFX 시트는 기존 **CC0(GitHub)** 팩과 자체 제작분만 씁니다.

## 26. 10인 비오의 고해상도 오리지널 아트 — `fx/ult_art_atlas_a.webp` · `fx/ult_art_atlas_b.webp`
- **자체 제작(오리지널 AI 이미지 생성 · `images` 도구)**. 무사 10인 각자의 비오의를 상징하는 1024×1024 원화 10장을 새로 생성했습니다(외부 IP·기존 작품 모사 없음).
- 가공(`tmp/ult_v12_atlas.py`): 검은 배경 → **스크린 키**(알파 = 밝기 정규화, RGB = 언프리멀티플라이 → 가법(lighter) 합성 시 원화 그대로 복원, 배경은 완전 투명) → 내용 경계 크롭 → 프리멀티플라이드 LANCZOS로 **640×640 셀**에 맞춤 → 5×1 아틀라스 2장.
  - `fx/ult_art_atlas_a.webp` — 3200×640 RGBA WebP(q84 · alpha q92) · 1,225,244바이트 (1~5번)
  - `fx/ult_art_atlas_b.webp` — 3200×640 RGBA WebP(q84 · alpha q92) · 1,188,806바이트 (6~10번)
- 원화 출처: `tmp/ult_v12_raw/u01.png` ~ `u10.png` (프롬프트 기록은 `tmp/sky_v12_*` 스크립트와 함께 보존).

| # | 무사 | 아트 내용 |
| --- | --- | --- |
| 1 | 연화 | 진홍·금빛 대형 퇴마 주술진 + 흩날리는 부적 폭풍 · 벚꽃잎 |
| 2 | 청풍 | 거대한 푸른 초승달 일섬 + 쇄도하는 만검 검기 폭풍 |
| 3 | 흑영 | 보라·은빛 그림자 분신들 + X자 암살 참격 · 수리검 |
| 4 | 화련 | 붉은 화룡이 감싼 업화 화염 포격 · 불꽃 회오리 |
| 5 | 백설 | 거대한 청백 빙하 결정 창 + 절대영도 서리 폭풍 |
| 6 | 뇌전 | 황금빛 천벌 번개 용 + 낙뢰 기둥 |
| 7 | 금강 | 금빛 천수관음 · 만다라 금강저 광륜 · 연꽃 광좌 |
| 8 | 월하 | 분홍·자줏빛 구미호 여우 영혼 + 초승달 · 꽃잎 소용돌이 |
| 9 | 독고 | 취록색 만독 연꽃 + 맹독 비수 · 독안개 |
| 10 | 천성 | 황금·하늘빛 성광 대궁 + 쏟아지는 유성 광선비 |

- 런타임: 부팅 때 WebP 2장 로드 → 첫 출격 `ensureFxReady()`에서 오프스크린 캔버스로 1회 베이킹 후 **무사별 640² 셀 캔버스 10장(`ULT_CELLS`)으로 크롭** → 프레임마다 `drawImage` 1회(가법 `lighter`, 소스 렉트 없음). 컷인 안의 원형 메달도 같은 셀을 배너 베이킹 때 사용합니다.

## 27. 차지샷 개편 v12 — 무사별 소환수·특수 탄막 (`fireCharge`)
- 기존 단발/원형 폭발 차지샷 대신, 무사마다 고유한 **소환수·연쇄 탄막이 화면 앞으로 펼쳐져 적을 쓸어버리는** 공격으로 재구성했습니다.
- 투사체는 기존 `G.pb` 구조에 `delay`(지연 발사) · `homing`(추적) · `pierce`(관통 · `hitFoes`로 적 1기당 1회만 타격) · `boom`(명중/소멸 시 소형 충격파 노바 `chargeBoom`) · `trail`(잔상 입자) · `fx`(소환수 시트 오버레이) 필드를 더해 구현(풀링 구조 유지, 프레임당 객체 할당 없음).
- 총 위력은 기존 차지샷과 동등하게 유지했습니다(실측: `tmp/sky_v12_verify/dmgcmp.json` — v11 백업과 같은 조건 보스/몹 피해 비교).

| 무사 | 차지명 | v12 구성 | 총 위력 (기존 → v12) |
| --- | --- | --- | --- |
| 연화 | 정화 대부적 淨化大符 | 퇴마 식신 여우령 6기 부채꼴 발사 → 추적 → 명중 폭발(12+폭발 6) | 104 → 108 |
| 청풍 | 일도양단 一刀兩斷 | 거대 초승달 검기 일섬(관통 44) + 궤적 따라 쇄도하는 소검 4자루(12×4) | 74(빔) → 92 |
| 흑영 | 암흑 폭풍 暗黑暴風 | 그림자 분신 3기 돌진 참격(24+폭발 10)×3 + 폭발 수리검 4(6×4) — 분신은 히어로 실루엣 `clone` vfx | 126 → 126 |
| 화련 | 천화포 天火砲 | 유도 화염 미사일 5발(14+폭발 6) + 화룡 포격탄(관통 12) | 88(빔) → 112 |
| 백설 | 절대영도 絕對零度 | 빙결 창 3연 관통(16×3) + 얼음 정령 3기 추적(8×3) | 64 → 72 |
| 뇌전 | 천벌 낙뢰 天罰落雷 | 연쇄 낙뢰 최대 6표적(64) + 전격 구슬 6기 쇄도(10×6) | 92 → 약 108 |
| 금강 | 금강격 金剛擊 | 거대 회전 금강저(관통 36) + 파동 충격파 2중(12×2) + 염주 4기(6×4) | 82 → 84 |
| 월하 | 구미환영 九尾幻影 | 구미호 영혼 8기 떼 부채꼴 → 추적 → 폭발(13+폭발 5) | 140 → 144 |
| 독고 | 만독침 萬毒針 | 만독 비수 9자루 부채꼴 관통 일제사(10×9) + 확산 독안개(22) | 76(빔) → 112 |
| 천성 | 성광궤적 星光軌跡 | 성광 대궁 관통 레이저(15/틱) + 유도 화살비 6발(9×6) | 80(빔) → 약 123 |

## 28. 비오의(飛奧義) 연출 개편 v12 (`ULT_*` · `drawUltArt` · `sweepFx` · `ultBeatFx` · `spawnUltChain`)
- **걷어낸 것**: `fx_atlas_c` 저해상도 원형 폭발 도트를 400~470px까지 확대해 화면을 하얗게 덮던 `spawnSkillVfx`의 대형 분기, 큰 원형 노바(`drawNova` — 이제 비오의/충격파 노바는 얇은 `shockwave` 링 + 컬러 잔광만), 발동 화면 플래시(0.9 → 0.5)와 대형 파티클.
- **새 연출**: 배경 암전 56% + 캐릭터 컬러 잔광 + 아트 중심 방사 집중선 64 + 횡단 궤적선 26(무사별 1회 베이킹, RS 1.5) → **고해상도 비오의 아트 가법 1블릿**(0.02~0.22초 0.64→1.0 스케일로 등장, 1.10~1.62초 잔광처럼 페이드, 회전 리샘플 없음) → 발동 순간 + 0.14/0.42/0.72초 3비트마다 캐릭터별 **왼→오 횡단 대공세**(`sweepFx` — 등속 `keepV`, 화면 밖 블릿 컬링) → **슬림 컷인 배너**(360×108 · 초상화 사선 프레임 + 비오의 아트 원형 메달 + 한자 명칭 33px + 한글 스킬명, 상단 y=36, 0.12초 인 / 0.68초 홀드 / 0.16초 아웃) → 카메라 쉐이크(발동 22, 비트 10~14).
- 비오의 피해량·노바·뇌전 낙뢰 수치는 v11과 동일합니다(`dmgcmp.json` 실측 일치 — 연출만 교체).

| 무사 | 비오의 | v12 횡단 대공세 (CC0 시트 + 자체 베이킹) |
| --- | --- | --- |
| 연화 | 대결계 정화광 大結界淨化光 | 정화광·치유 십자·별 폭풍 3차 횡단 + 주술진 루프 |
| 청풍 | 만검귀종 난무 萬劍歸宗亂舞 | 초승달 일섬 + 소검 폭풍(`crescent_slash`·`slash_sharp`·`thin_slash`) |
| 흑영 | 암흑 분신 폭풍 暗黑分身暴風 | 분신 3기 돌진 + X자 참격(`slash_shadow`) + 워프 |
| 화련 | 천화대폭발 天火大爆發 | 화룡 포격(`large_fireball`) + 화염 개화·버섯 폭발 + 폭발 3차 |
| 백설 | 절대영도 빙결파 絕對零度氷結波 | 빙하 결정 창(`ice_burst`) + 빙결 참격 2차 + 결정 폭발 + 빙결 가시 |
| 뇌전 | 천벌 낙뢰진 天罰落雷陣 | 뇌운·뇌룡(`sky_thunder`) + 낙뢰 기둥(`bolt_blue` 2차·`plasma_beam`) + 전장 낙뢰 |
| 금강 | 금강불괴 대폭발 金剛不壞大爆發 | 천수 광륜(`shield_gold`·`hex_shield`) + 대지 강타·에너지 링·금강저 파동 |
| 월하 | 구미환영 난무 九尾幻影亂舞 | 여우불 영혼(`spirit_pink`) + 월인 + 여우불·별·꽃잎 3차 |
| 독고 | 만독천하 폭풍 萬毒天下暴風 | 만독 연꽃(`poison_bloom`) + 독안개·독구름 3차 |
| 천성 | 은하유성우 銀河流星雨 | 성광 대궁(`beam_star`) + 유성 5발 낙하 + 플라즈마·에너지 링 3차 |

## 29. 최적화 요약 (v12)
- **FX 시트 개별 소형 캔버스 베이킹**: 대형 아틀라스 3장(2048×1920 · 2048×1772 · 2048×4900)에서 매 블릿 소스 렉트를 뜨던 방식 → 시트마다 제 프레임 영역만 잘라낸 개별 캔버스(`FXIMG[key]`, `ax/ay=0`)로 크롭하고 원본 아틀라스 캔버스는 해제. 헤드리스 JS render 시간 **8~11ms → 0.7~0.9ms**.
- 비오의 배경 합성 캔버스 RS 2 → 1.5(SS 1.5와 1:1 — 프레임마다 2배 캔버스를 줄여 그리던 리샘플 제거).
- 비오의 아트는 아틀라스 소스 렉트 대신 무사별 640² 셀 캔버스 1블릿 · 회전 스웨이 제거(축 정렬) · 별도 잔광 블릿 제거 · 아트 크기 300.
- vfx `spr` 화면 밖 컬링 추가 · 차지 잔상 입자 간격 0.05→0.075초 · 관통 차지탄은 적 1기당 1회 타격(`hitFoes`).
- 검증(헤드리스 Chromium · 수라 10장 = 보스 2형태 + 몬스터 20기 + 2.6초마다 비오의 + 0.9초마다 차지 연사, 8초 × 3회 중앙값):
  데스크톱 1280×800 **55.2~56.0fps** · 모바일 390×844@2x **56.4~56.9fps** · 콘솔 에러 0 · 가로 오버플로 0 · JS render 0.7~0.9ms.
  (단일 회차 verify 실측: 데스크톱 55.1~56.1 · 모바일 56.3~57.1fps. 어댑티브 SS 1.5~1.75.)
- 업로드 대상 **72파일 · 18.84MB** (한도 80파일·30MB 이하 — 아트 아틀라스 2장 +2.30MB).
- 확인 시트: `downloads/sky_blade_ult_v12.png` (아트워크 10종 · 10인 차지샷 · 10인 비오의 · v11→v12 전후 비교).
  스크립트 `tmp/ult_v12_atlas.py` · `tmp/sky_v12_verify.py` · `tmp/sky_v12_sheets.py` · `tmp/sky_v12_perf.py` · `tmp/sky_v12_fps_bench.py` · `tmp/sky_v12_dmgcmp.py`.


---

# v17 추가분 (파워업(P)·필살기(B) 드롭 아이템 스프라이트 · 드래그 중에만 기본탄 발사 · 2026-12-19)

## 30. 파워업(P)·필살기(B) 아이템 아틀라스 — `sprites/items_atlas.webp` (자체 생성 아트)
- **자체 제작(오리지널 AI 이미지 생성 · `images` 도구)**. 기존에는 초록/파랑 네모 + 글자로 그린 단순 도형이었던
  드롭 아이템 `P`(파워업)·`B`(필살기)을 수묵무협·오락실 아케이드 화풍의 2D 비트맵 스프라이트로 교체했습니다
  (외부 게임·캐릭터 IP, 기존 작품 모사 없음).
- `sprites/items_atlas.webp` — **2열×1행 · 셀 128×128 · 256×128 RGBA WebP(q90, 17.6KB) 1장**
  - **P (파워업)** — 비취·청옥빛 신검 패(다이아몬드 형태) + 금빛 테두리와 검(劍) 문양, 중앙에 금빛 **P**, 청록 발광 후광
  - **B (필살기)** — 주홍·금빛 비오의 옥쇄(원형 인장) + 룡 문양 금테, 중앙에 금빛 **B**, 화염 문양과 적금빛 후광
- 가공(`tmp/sky_items_atlas.py`): 흰 배경 → 가장자리 플러드필 알파 키잉 + 디프린지(`sky_cg_key.key_white_bg`)
  → 128px 셀에 맞춤(프리멀티플라이드 리샘플) → 실루엣 블러 기반 은은한 외곽 후광 합성 → WebP.
  원화: `tmp/sky_items_raw/p01.png` · `b01.png` (1024×1024).

## 31. 아이템 렌더링 — 부팅 시 1회 오프스크린 베이킹
- 부팅(`loadPromise`) 때 `bakeItemAtlas()`가 아틀라스를 **40×40px(20 디자인 px × SS_MAX 2) 오프스크린 캔버스 2장**으로
  고품질 다운스케일해 두고, 인게임 `G.items` 렌더는 `drawImage` 1회(20×20 디자인 px)만 수행합니다
  (WebP 재디코드·매 프레임 스케일 없음). 아틀라스 로드 실패 시에만 기존 도형 스프라이트로 폴백합니다.
- `P`/`B` 통과 이동(120px/s · 자석 없음 · x<-24 제거), 보유 상한 5개, 획득(+500점 초과분 포함) 로직은 그대로 유지했습니다.
- 파일 수 73 → **74개**(CREDITS.md 제외 업로드 대상 73개 · 총 18.85MB, 한도 80개·30MB 이하).

## 32. 기본탄 발사 조건 변경 (사용자 추가 요청 · v17)
- 기본탄(일반 공격·보조탄)이 자동 연사되지 않고, **캔버스 터치·드래그(포인터 누름) 중이거나 키보드 공격키(Space·Z)를
  누르는 동안에만** 발사되도록 변경했습니다. 손을 떼면 즉시 발사가 멈추고 첫 탄 대기(`fireT`)가 0으로 리셋됩니다.
- 한 손 드래그 차지(1.00초 완충 → 손 떼면 차지샷, 40% 미만은 취소)는 그대로이며, 드래그 중에는 기본탄 연사와
  차지 충전이 함께 진행됩니다. 스마트 오토(탄막 회피·자동 필살기)는 기본탄을 대신 쏘지 않습니다.
- 키보드: **Space·Z = 발사(누르는 동안)** · **X = 필살기 비오의**(기존 Space 필살기 단축키에서 이동) · Shift = 차지 유지.

## 33. 검증 (v17)
- 헤드리스 Chromium 모바일 390×844@2x · 데스크톱 1280×800 — 콘솔 에러 0 · 가로 오버플로 0.
- 아이템: `items_atlas` 256×128 로드·40px 베이킹 확인, 미획득 통과 3.05초 후 소멸(power/bombs 불변),
  획득 시 P 1→2→3(상한), B 1→2→3→4→5→5→5(초과 +500점), 전장 캔버스 픽셀 샘플링으로 P(비취)·B(주홍) 렌더 확인.
- 발사 조건 실측: 아무 입력 없는 1.2초 정지 상태 기본탄 0발 · 실제 포인터 down+move 중 연사 3→4발(가속 확인) ·
  손 떼면 정지(새 탄 0, 짧은 드래그 24%는 차지샷 없음) · 1.0초 완충 후 손 떼면 차지샷 1회 발사 ·
  Space/Z 누르는 동안 4발 → 떼면 정지(필살기 미소모) · X로 필살기 1회 감소 · Shift 차지 정상.
- 성능: 수라 10장(보스 2형태 + 잡몹 18기) 드래그 연사 중 모바일 60.0fps · 데스크톱 60.0fps (p95 16.7ms).
- 확인 시트: `downloads/sky_blade_items_v17.png` (아틀라스 원본·실제 크기·전장 합성·모바일/데스크톱 전/후 비교).
  스크립트 `tmp/sky_items_atlas.py` · `tmp/sky_v17_verify.py` · `tmp/sky_v17_sheet.py` · `tmp/sky_v17_before_shot.py`.
