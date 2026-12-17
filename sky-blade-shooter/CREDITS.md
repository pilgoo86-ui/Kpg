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
