# 신시: 천부의 시대 — 미니앱 제작 노트

## 파일
- `index.html` — 게임 전체(단일 파일, 외부 요청 0). UI·전투·마을·모달·미니게임이 모두 들어 있다.
- `sprites/*.png` — 실제 2D 비트맵 투명 PNG 27장. 로비/도감은 `<img>`, 전투는 `ctx.drawImage`(imageSmoothingEnabled=false).
- `sprites/equip_icons.png` — 장비 아이콘 34종 스프라이트시트(6×6칸, 칸 128px, 768×768, 투명 PNG). 장비 종이 인형·가방 30칸·툴팁 머리·대장간 강화/제작 카드에 `.eic`(CSS 스프라이트 크롭 `<img>`)로 그린다. `tools/sinsi_equip_icons.py`가 SVG 34종을 만들어 헤드리스 Chromium으로 렌더링한다(자체 제작 아트워크).
- `fx/*.png` — 스킬·전투 이펙트용 스프라이트시트 46장(가로 스트립, 프레임 정사각형). 전부 CC0 공개 에셋을 가공한 것 — 출처는 `CREDITS.md`.
- `fx/manifest.json` — 시트별 프레임 수·크기·원본 코드(다시 만들 때 쓰는 대장, 페이지는 읽지 않는다).

## v2 (2026-12-18) 추가
### 1) 자연스러운 이동 모션
- 속도 기반 가감속(가속 920·감속 1450 px/s²). 스틱/키를 놓으면 바로 서지 않고 미끄러지듯 멈춘다.
- 걸음 주기(`walkPh`)에 맞춘 상하 바운스 + 찌그러짐/늘어남(squash & stretch), 진행 방향 기울기(lean), 공격 시 런지(lunge).
- 발자국 먼지 파티클(`G.parts`, 최대 190개) — 지역별 색: 신단수 흙·풀, 도깨비 장터 등불빛, 여우 고개 잎, 용소 물보라, 백두 설원 눈, 황천 재.
- 플레이어·동료 3인·요괴·보스·분신 모두 같은 연출을 공유한다.

### 2) 스킬 이름에 맞춘 이펙트
- `skillVfx()`가 24개 직업 스킬 id별로 전용 연출을 만든다: 검무 연격(3연 검강), 매화 검기(매화잎), 화랑도(금빛 기둥), 백운 검진(구름 검진), 씨름 메치기(붙잡기+지진), 철퇴 강타(균열), 방패의 벽(돔), 만인지력(지휘 파동), 편전 저격(관통 광선), 각궁 연사(7발 부채), 매의 눈(안광), 산성비(화살비), 작두굿(치유 기운), 방울 흔들기(방울 파동), 신내림(강림 기둥+탈), 씻김무(물결+꽃잎), 부적 폭(부적 5장+화염), 오행진(오행 노드 회전), 결계(결계 돔), 천둥부적(번개 연쇄), 탈춤 분신(탈 3개), 쌍단검 연격(교차 참격), 표독(독기), 그림자 습격(그림자 손아귀+대형 참격).
- 이펙트는 `G.fx`에 `{type:'spr', n:시트이름}`으로 들어가 `drawSprFx()`가 `ctx.drawImage(sheet, fx, 0, fw, fh, …)`로 프레임을 재생한다. 회전·확대·가로/세로 비율(지면 원근은 sq 0.5)·알파·가산 합성(`lighter`)을 프레임마다 적용한다.
- 스킬명 콜아웃: 쿨 13초 이상은 크게, 9초 이상은 작게. 캔버스에 영웅 머리 위로 떠오르며 그려져 HUD와 겹치지 않는다. 보스 패턴(원한의 탄막·분노의 돌진·망자의 소환·원혼의 장판)도 작게 표시.
- 영력(MP) 자원 추가: 스킬 사용 시 소모, 초당 회복. HUD 체력바 아래 파란 게이지.

## v3 (2026-12-18) — 스킬 이펙트를 스프라이트시트로 전면 교체
- 도형(호·원·선·다각형)으로 그리던 스킬·전투 이펙트를 **전부 실제 애니메이션 스프라이트시트 재생**으로 바꿨다. `drawV2Fx()`의 arc/pulse/spark/pillar/dome/totem 등 20여 종 도형 그리기와 `ringFx`/`swingFx`/`deathFx`/`boltFx`의 도형 구현을 없앴다.
- 새 엔진: `FXS`(시트 대장) + `sfx(name, {x,y,size,rot,flip,sq,a,add,dur,delay,vx,vy,f0,f1,loop,spin,grow,fade})` + `drawSprFx()`/`drawSheet()`. 한 스킬을 여러 시트의 조합(검격+충격+연기)으로 연출하고, `delay`로 순차 재생한다.
- 24개 절기 전부 새 연출: 검무 연격(3연 검격+금빛), 매화 검기(꽃잎 3갈래 비행), 화랑도(금빛 기둥), 백운 검진(칼바람 회오리+겹호), 씨름 메치기(지진+연기), 철퇴 강타(충격파+폭발), 방패의 벽(실드 파형), 만인지력(충격파 중첩), 편전 저격(관통 화살), 각궁 연사(3발 시트+명중), 매의 눈(마력 나선+마법진), 산성비(낡은 구름+화살 낙하), 작두굿(치유 광), 방울 흔들기(황금 파동), 신내림(마력 기둥+마법진+번개), 씻김무(빛 정화+꽃잎), 부적 폭(불덩이→폭발), 오행진(회전 마법진+오행 5색), 결계(실드+마법진), 천둥부적(구름+낙뢰+연쇄 번개), 탈춤 분신(그림자 소용돌이), 쌍단검 연격(교차 참격), 표독(독구름), 그림자 습격(그림자 수렴+암격).
- 일반 공격·동료 공격은 검격 시트, 피격은 불똥 시트, 사망은 연기+불똥, 회피 잔상은 안개 시트.
- **투사체가 보이게 됐다**: 지금까지 `G.projs`는 충돌 판정만 있고 그리지 않았다. 이제 화살은 `fx/arrow`, 적의 탄은 `fx/fireball` 시트가 속도 방향으로 회전해 날아간다.
- 보스 장판·오행진 바닥은 마법진 시트를 지면 원근(sq 0.5)으로 깔고 회전, 보스 예고 원은 그림자 시트로 깔아 위험을 알린다. 버프 오라·보스 오라는 마법진/그림자 시트.
- 발밑 먼지(`G.parts`)는 도형 대신 안개 시트를 아주 작게 깔아 그린다(지역별 색 대신 지역별 밀도 유지).
- **도사·자객 스프라이트 교체**: 《그믐야행》에서 가져와 화풍이 달랐던 두 직업을 새로 그려 화랑·장사·신궁·무당과 같은 화풍(반실사 무협 일러스트, 176px 높이, 투명 PNG)으로 맞췄다. 배경은 마젠타 크로마키로 뽑고 실루엣 테두리의 번짐을 지웠다(`tools/new_heroes.py`).
- **이야기 텍스트**: 6개 땅에 `lore`·`night`, 6원혼에 `epithet`(별칭), 6신수에 `lore`, 6직업에 `motto`, 신화 등급 장비에 `MYTHIC_FLAVOR`(부위별 2종)를 넣었다. 땅 목록·도감(원혼·신수)·직업 선택 카드·아이템 툴팁에 표시된다. 초안은 NVIDIA NIM LLM(`poolside/laguna-xs-2.1`, `stepfun-ai/step-5-preview`)에게 뽑아 게임 문체에 맞게 다시 썼다.
- 성능: 시트 34장 합계 **0.66MB**, 프레임당 `drawImage` 1회. 18마리 몹+스킬 연사에서 55.8fps(같은 조건의 교체 전 버전 45.9fps), 일반 전투 59fps.
- 검증 훅 추가: `__SN.fx()`(시트 로드 상태), `__SN.fxlive()`(현재 재생 중인 이펙트), `__SN.fxcount()`.

### 3) 디아블로2식 스탯·장비·인벤토리
- `openCharacter(tab)` → 전체 화면 시트. 필드 HUD의 `장` 버튼, 마을의 `캐릭터`·`가방` 카드로 연다. 키보드 `C`/`B`.
- **스탯**: 힘(STR)·민첩(DEX)·활력(VIT)·마력(ENE). 레벨업마다 +5P(생성 시 5P), `자동 배분`, 마을/시트에서 무료 `초기화`.
- **파생 능력치**: 공격력(힘 1.55/포인트 + 무기 강화), 방어력(장비+민첩 0.55 → 피해 감소%), 치명타(민첩 0.25%/P), 회피·명중·흡혈, 최대 체력(활력 9/P), 최대 영력(마력 7/P), 오행 저항, 이동 속도·경험치·엽전 배율.
- **종이 인형(paper doll)**: 3열 격자에 투구·목걸이·반지(좌/우)·무기·보조장비·허리띠·장갑·장화, 가운데는 갑옷 슬롯 + 영웅 미리보기. 등급별 테두리(흰·파랑·노랑·주황).
- **가방**: 6×5(30칸) 격자. 등급은 테두리와 점 색. 탭하면 착용 장비와 비교 툰팁(▲/▼), 반지는 좌/우 선택 장착, 장착·해제·판매·장비 강화(+8%/단계, 최대 10).
- **아이템**: 10부위 베이스(환도·각궁·철퇴·부적·방울·쌍단검 등) + 한국 설화 접두어. 접사 17종(힘·민첩·활력·마력·공격력·공격%·방어력·방어%·체력·영력·치명타·흡혈·이동·경험치·엽전·오행저항·회피·명중). 등급 4단계(일반/마법/희귀/신화)는 접사 개수와 배율이 다르다.
- **드랍**: 요괴 30%·정예 92%·원혼 3개 확정(희귀 이상). 땅에 보석처럼 떨어지고 자동 줍기(기본 켜짐) 또는 걸어가서 줍기. 가방이 가득 차면 바닥에 남는다.
- **대장간 연동**: 기존 전체 강화(20단계) 유지 + 착용 부위별 강화 + `장비 제작`(레벨 기준 무작위 부위). `일반·마법 일괄 분해`, `자동 장착`.
- 기존 저장(`localStorage['sinsi_rpg_v1']`)과 호환: v1 저장을 읽으면 `(레벨-1)×5` 포인트를 지급하고 빈 가방·장비를 만든다.

### 4) 검증
- `tmp/sinsi_v2/verify_v2.py` — 모바일 390×844 / 데스크톱 1280×800, 콘솔·페이지 오류 0, 가로 넘침 0, 이동 가감속 램프, 스킬 이펙트·콜아웃, 스탯 배분/초기화→파생 변화, 장착/해제, 자동·수동 루팅, 분해, 저장/재로드, v1 저장 마이그레이션, fps(전투 60.6 / 필살기 57.5).
- `tmp/sinsi_v2/shots_final.py` — `downloads/sinsi_v2_battle_vfx.png`, `downloads/sinsi_v2_d2_stats_equip.png`, `downloads/sinsi_v2_d2_inventory.png`.
- 기존 `tools/sinsi_verify.py`(전투·지역·보스·씨름·방어전·시련·저장)도 그대로 통과.

## v4 (2026-12-18) — 절기 무한 순환 버그 · 몬스터 수 · 장비 이미지
### 1) 24절기 무한 순환 버그 수정
- 원인: 밤→낮 전환 때 `setNight(false)`가 `G.dayT`를 0으로 되돌리지 않아(수동 전환일 때만 0), `G.dayT`가 `dayLen + nightLen`(약 260) 위에 그대로 남았다. 다음 프레임부터 낮→밤→다음 절기가 매 프레임 반복됐다.
- 수정: `updateDayNight()`에서 한 바퀴(낮 150초 + 밤)가 끝나면 `G.dayT = 0; S.dayT = 0;`로 되돌린 뒤 낮 전환·절기 +1을 한 번만 수행한다. 필드 외 모드(수련·백귀야행)에서는 시간이 흐르지 않는다.
- 저장 가드: `sanitizeTimeState()`가 로드(`migrateState`)와 필드 진입(`initField`) 때 `S.term`을 0~23으로 정규화하고, `S.dayT`가 위상 범위(낮 0~150, 밤 150~150+nightLen)를 벗어나거나 음수/비숫자면 깨끗이 초기화한다. 이미 오염된 `dayT:99999` 저장도 0(밤이면 150)에서 다시 시작한다.
- 검증 훅: `__SN.dayNight()`, `__SN.advanceDay(dt)`.

### 2) 몬스터 수 축소 ("몬스터숫자 조금만 줄여봐 너무 많이나와")
- 필드 첫 입장 9 → **5** (`FIELD_MOB_INIT`), 필드 동시 상한 8 → **5** (`FIELD_MOB_CAP`), 일반 스폰 간격 1.6 → **2.4초**.
- 백귀야행(마을 방어) 동시 상한 10 → **6** (`DEFENSE_MOB_CAP`). 낮↔밤 전환 시 추가 스폰도 상한(5)을 넘지 않게 조정.

### 3) 장비 실제 이미지 추가 ("장비들 이미지 추가해줘")
- `sprites/equip_icons.png` — 128×128칸 34종(무기 8: 환도·운검·철퇴·각궁·부적·방울·쌍단검·신장의 창 / 투구 4 / 갑옷 4 / 장갑 3 / 허리띠 3 / 장화 3 / 보조 3 / 목걸이 3 / 반지 3). 6×6 격자 768×768.
- 장비 화면 종이 인형 10칸(빈 칸은 회색 실루엣 아이콘), 가운데 갑옷 칸 좌상단 갑옷 배지, 가방 6×5 30칸, 아이템 툴팁 머리(48px), 대장간 착용 장비 강화 카드(38px)·제작 9부위 아이콘 줄에 표시.
- 구현: `EQUIP_ICONS`(부위별 베이스 이름 → 시트 번호), `equipIconHTML(it, key)`/`equipIconByIdx(idx, empty)`, CSS `.eic`(칸 크기 컨테이너에 `width/height:600%`, `--c/--r`로 크롭). `image-rendering:auto`로 축소 선명도 유지.
- 제작: `tools/sinsi_equip_icons.py` (SVG 아트워크 → 헤드리스 Chromium 렌더 → PIL 2× 다운샘플 → `sprites/equip_icons.png`).

### 4) v4 검증
- `tools/sinsi_fix_verify.py` → `tools/sinsi_fix_verify.json` (모바일 390×844 · 데스크톱 1280×800): 콘솔/페이지 오류 0, 가로 넘침 0, 스프라이트 27/27 + fx 34/34 + equip_icons 768×768 로드, 하루 넘어 절기 정확히 +1(프레임마다 반복 없음)·낮으로 돌아간 뒤 150초까지 밤 false 유지, 오염 저장 4종 정리, 필드 최대 5마리·백귀야행 최대 6마리, 장비/가방/툴팁/대장간 아이콘 전부 `naturalWidth > 0`.
- 스크린샷: `downloads/sinsi_fix_field.png`, `downloads/sinsi_fix_equip.png` (+ `sinsi_fix_bag.png`, `sinsi_fix_forge.png`, 데스크톱 `sinsi_fix_*_desktop.png`).

## v5 (2026-12-18) — 4슬롯 · 솔로 · 자동 편의 · 화려한 모션
### 1) UX 편의 4종
- **낮/밤 남은 시간 게이지**: 필드 HUD 왼쪽 `#phase-box`에 `낮 1:42` / `밤 1:18` 같은 남은 시간과 줄어드는 진행 바. 밤에 씻기지 않은 땅이면 `귀문 열림` 표시가 붉게 빛난다. 방어전은 `수비 0:45 · 방어도`, 시련은 `시련 N관`을 보여준다.
- **자동 회복**: `자동` 모드 중 체력 35% 미만이면 약첩(1개당 체력 42% 회복)을 자동으로 쓰고, 약첩이 없으면 8초 간격으로 20% 안전 회복(1초 무적 + 2.5초 방어). 약첩은 시작 시 5개, 한약방에서 5개 단위로 구매(60+레벨×10 엽전, 불가사리 −20%), 전투 HUD의 `약` 원형 버튼(또는 E키)으로 수동 사용도 가능.
- **자동 스탯 토글**: 능력치 패널의 `자동 스탯 켜짐/꺼짐` 버튼(또는 설정), 필드 HUD 칩에 표시. 켜면 남은 포인트를 즉시 배분하고, 레벨업마다 직업 주능력치(AUTO_WEIGHT)에 5P를 자동 배분한다.
- **종이 인형 빠른 교체**: 장비 탭에서 10개 부위 중 하나를 누르면 같은 부위 가방 장비가 인라인 목록(`.qswap`)으로 펼쳐진다. 베이스·접사별 `▲/▼` 비교, 종합 ▲/▼ 화살표, 1탭 `장착`/`판매`, 현재 장비 `해제`/`강화`. 반지는 좌/우 슬롯 어느 쪽을 눌러도 가방의 모든 반지를 보여준다.
- **신수 쿨다운 HUD**: 필드 왼쪽 `#spirit-hud`에 신수 아이콘·이름·기술명·남은 초·진행 바. 발동 순간 테두리가 번쩍(`cast` 애니메이션)이고 신수 위에 빛 링(`ward_light`)·반짝임(`sparkle`)이 터지며 기술명이 떠오른다. 6신수 active에 기술명 추가(수호의 울타리·쇠먹이 폭발·홀림의 춤·청룡 번개·백호의 돌진·태양의 화살).

### 2) AI 동료 제거 — 솔로
- 동료 스폰·`#party-hud`·`#tactics` 작전 바·마을 `함께 가는 동료` 칸 삭제. `G.party`는 항상 빈 배열, 저장 파티도 비운다.
- 솔로 밸런스: 최대 체력 `직업HP×1.12 + 레벨×27 + 활력×10`, 공격력 `직업×1.12 + 레벨×4.1 + 힘×1.65`, 방어(민첩 0.6·125), 비피격 재생 0.6%→1.2%/초, 보스 부하 소환 3/2→2/1마리, 백귀야행 방어도 피해 9→8. 6개 땅·보스 진행을 혼자서도 돌 수 있게 조정.

### 3) 마을에서 장비·스탯
- 두레 마을 `들로 나가기` 옆에 `장비 · 스탯` 버튼(`#vil-char`)을 두어 언제든 바로 `무명객의 서`를 연다. 닫으면 마을로 복귀하며 화면을 갱신한다.

### 4) 게임 저장 슬롯 4개
- 키: `sinsi_rpg_slot1`~`sinsi_rpg_slot4`, 활성 슬롯 `sinsi_rpg_active`. 저장 시마다 현재 슬롯에 자동 저장.
- 타이틀: `이어하기 · 슬롯 N 이름` + 4칸 슬롯 스트립(직업 스프라이트·Lv·이름, 빈 슬롯은 점선). `저장 슬롯` 버튼으로 전용 화면(`#slots`)을 열면 슬롯마다 직업 스프라이트·이름·Lv·지역·씻김·저장 시각이 보이고 `불러오기` / `새로 시작`(기존 기록 덮어쓰기 확인 모달) / `지우기`(확인 모달) / `이 슬롯에 저장`이 가능하다.
- 마을·필드의 설정/메뉴에서도 `저장 슬롯` 열기 가능(필드에서 열면 일시정지, 돌아오면 재개). 플레이 중인 슬롯은 덮어쓰기 저장만 허용.
- 기존 `sinsi_rpg_v1` 저장은 첫 로드 시 슬롯 1으로 한 번만 자동 이전(`sinsi_rpg_migrated` 플래그)하며 원본 키도 남겨 둔다.

### 5) 깃허브 CC0 시트 12장 + 화려한 모션
- open-RPGFXS에서 12장 추가(FX 34→46장, 업로더블 PNG 62→74장, 전체 파일 78개 ≤ 80): `swing_trail`, `slash_cross`, `slash_cross_fire`, `slash_cross_ice`, `bolt_stream`, `impact_rock`, `impact_ice`, `ward_light`, `ward_fire`, `shards`, `leaves_fall`, `sparkle`. (`CREDITS.md` 참고, `tools/sinsi_v5_fx.py`로 재생성)
- **잔상(ghost)**: 회피(3겹)와 돌진 스킬(4겹)에 반투명 영웅 고스트(`G.ghosts`+`#addGhost`)가 남고 발밑에 연기·낙엽이 퍼진다. `drawGhosts()`가 가산 합성으로 빛을 입힌다.
- **무기 궤적**: 기본 공격·근접 스킬마다 빛나는 호 궤적(`G.trails`+`#addTrail`/`drawTrails`)이 휘어지며 사라진다. 기본 공격은 `swing_trail` 시트를 겹쳐 그린다.
- **히트스톱·카메라 펀치**: 치명타 0.045초·스킬 적중 0.028초 시간이 16%로 늦춰지고, 치명타·큰 스킬·돌진에서 카메라가 살짝 밀린다(`hitStop()`, `punchCam()`).
- **컷인 버스트**: 쿨 13초 이상 스킬은 화면을 가로지르는 사선 띠와 큰 기술명·글리프(`G.cutin` → `drawCallout`), `ward_light`+`magic_circle` 버스트를 추가로 낸다.
- **치명타·원소 데미지 팝업**: 치명타는 `★숫자 + 원소` 크게·금색 글로우, 원소 스킬은 원소 문자(화·빙·뢰·독·암·금·지·매·관·치)와 색으로 구분된 팝업이 튀어오른다(`floatText` 옵션, `drawTexts` 팝 스케일).
- 스킬 24종 전부 새 시트 레이어 추가(교차 베기·연쇄 번개·바위/얼음 충격·빛/불 수호 링·파편·낙엽·반짝임).

### 6) 몬스터 수
- 필드 첫 입장 6마리(`FIELD_MOB_INIT`), 동시 상한 7마리(`FIELD_MOB_CAP`), 스폰 간격 1.9초(`FIELD_SPAWN_INTERVAL`), 백귀야행 동시 상한 8마리(`DEFENSE_MOB_CAP`).

### 7) 기타 다듬기
- 정예 요괴: 발밑에 금빛 마법진 링+글로우, `◆ 정예 이름` 금빛 외곽선.
- 전리품 줍기: 반짝임+빛무리 파티클, 자동 줍기 빨려올 때 반짝이는 궤적.
- 전투 HUD: 약첩 버튼, 자동 스탯 칩, 신수 HUD, 낮/밤 게이지. (작전 바·동료 칩 자리 대체)

### 8) v5 검증
- `tools/sinsi_v5_verify.py` → `tools/sinsi_v5_verify.json` (모바일 390×844 · 데스크톱 1280×800 각 96항목 전부 통과): 콘솔/페이지 오류 0·가로 넘침 0, 스프라이트 27/27 + FX 46/46 + equip_icons 768×768, 파일 78개(≤80), 슬롯 이전·새게임·저장·불러오기·삭제·확인 모달·재시작 유지, 동료 0·마을 장비버튼·빠른 교체(장착/판매/해제/반지)·자동 스탯 토글·레벨업 자동 배분, 낮/밤 게이지 감소·밤 전환·절기 넘김, 신수 HUD·쿨다운 감소·발동 플래시, 자동 약첩/안전 회복/수동 약 버튼, 필드 7마리·방어전 8마리, 잔상·궤적·컷인·히트스톱·펀치·원소/치명타 팝업.
- 스크린샷: `downloads/sinsi_v5_slots.png`, `downloads/sinsi_v5_field.png`, `downloads/sinsi_v5_village_equip.png`.

## 스프라이트 구성 (27)
- 직업 6: hero_hwarang, hero_jangsa, hero_singung, hero_mudang, hero_dosa, hero_jagaek
- 요괴 9: mob_akgwi, mob_jangdok, mob_bulgae, mob_heotgeot, mob_dalgyal, mob_eoduksini, mob_geuseundae, mob_dokkaebi, mob_haetaegoe
- 원혼(보스) 6: boss_chasa, boss_dokkaebi, boss_gumiho, boss_imugi, boss_jangsan, boss_siwang
- 신수 6: spirit_haetae, spirit_samjogo, spirit_bulgasari, spirit_baekho, spirit_gumiho, spirit_cheongryong

### 제작 경로
- `tools/sinsi_sprites.py` — `tools/sinsi_src/*.png`(마젠타 크로마키로 새로 생성한 4종)에서 키아웃·크롭·리사이즈.
- 나머지 23종은 기존 《그믐야행》 스프라이트(한국 설화 소재)를 재가공해 사용: 크롭 → 알파 정리 → 목표 높이 리사이즈, 청룡은 청색 틴트.
- 이미지 생성 크레딧이 도중에 소진되어(`energy_exhausted`) 나머지는 기존 비트맵을 재사용했다. 새로 그린 4종(화랑·장사·신궁·무당)만 픽셀아트 생성 결과 그대로다.

## 저장
- 슬롯 4개: `localStorage['sinsi_rpg_slot1'..'sinsi_rpg_slot4']` — 직업/성별/이름/레벨/경험/엽전/강화/음식버프/절기/낮밤/해금한 신수/씻김/시련/설정 +
v2: `stats{str,dex,vit,ene}`, `statPts`, `items[]`, `equip{10부위}`, `autoLoot`, `uidSeq` +
v5: `potions`, `autoHeal`, `autoStat`, `savedAt`. 활성 슬롯은 `sinsi_rpg_active`. 기존 `sinsi_rpg_v1`은 첫 로드 때 슬롯 1으로 1회 이전(`sinsi_rpg_migrated`).
visibilitychange·pagehide·레벨업·구매·지역 이동·보스 클리어·장비 장착/판매·루팅·약첩 사용 시 현재 슬롯에 자동 저장.

## 테스트 훅
`window.__SN` — `ready() scene() state() dom() dbg() sprites() draws() start(cls,gender,name) enter(mode,region) night(v) boss() killBoss() tactic(t) attack() skill(i) spawnNear(id,stun) spawnAt(id,dx,dy,stun) mobList() hitTest() skillTest(i) resetCds() god(v) auto(v) speed(n) forge() food(i) wrestle.open/jump/press termNext() regionUnlocked(i) modal.open/close exit() save() load() quiet(v)` +
v2: `char(tab) closeChar() tab(t) select(uid) selectSlot(key) derived() attrs() addStat(k,n) autoStats() resetStats() setLevel(n) giveItem(slot,rar,ilvl) fillBag(n) bagList() equip(uid,key) unequip(key) gear() sell(uid) junk() autoEquip() dropLoot(kind,dist) lootList() autoLoot(v) motion() callout() skillInfo() mp() fxCount() craft(slot) craftCost() pause(v)` +
v3: `fx()`(시트 46장 로드 상태) `fxlive()`(재생 중인 이펙트) `fxcount()`
v4: `dayNight()` `advanceDay(dt)` (절기·낮밤 검증용)
v5: `slots()` `slotLoad(n)` `slotLoadInGame(n)` `slotSave(n)` `slotNew(n)` `slotDelete(n)` `openSlots(mode)` `closeSlots()` `phase()` `spiritHud()` `spiritTrigger()` `grantSpirit(id)` `stageMobs(offs,id)` `potions(n)` `usePotion()` `autoStat(v)` `autoHeal(v)` `hurt(n)` `setHp(v)` `quickList(key)` `fancy()` `sync()` `dodge()` `gainExp(n)`

이펙트 에셋 출처·라이선스·가공 방법: `CREDITS.md` (open-RPGFXS · CC0 1.0).

검증 스크립트: `tools/sinsi_verify.py`, 스크린샷: `tools/sinsi_final_shots.py` (LD_LIBRARY_PATH=/workspace/tmp/sysroot 필요).
