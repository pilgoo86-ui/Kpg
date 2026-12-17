# 신시: 천부의 시대 — 미니앱 제작 노트

## 파일
- `index.html` — 게임 전체(단일 파일, 외부 요청 0). UI·전투·마을·모달·미니게임이 모두 들어 있다.
- `sprites/*.png` — 실제 2D 비트맵 투명 PNG 27장. 로비/도감은 `<img>`, 전투는 `ctx.drawImage`(imageSmoothingEnabled=false).

## v2 (2026-12-18) 추가
### 1) 자연스러운 이동 모션
- 속도 기반 가감속(가속 920·감속 1450 px/s²). 스틱/키를 놓으면 바로 서지 않고 미끄러지듯 멈춘다.
- 걸음 주기(`walkPh`)에 맞춘 상하 바운스 + 찌그러짐/늘어남(squash & stretch), 진행 방향 기울기(lean), 공격 시 런지(lunge).
- 발자국 먼지 파티클(`G.parts`, 최대 190개) — 지역별 색: 신단수 흙·풀, 도깨비 장터 등불빛, 여우 고개 잎, 용소 물보라, 백두 설원 눈, 황천 재.
- 플레이어·동료 3인·요괴·보스·분신 모두 같은 연출을 공유한다.

### 2) 스킬 이름에 맞춘 이펙트
- `skillVfx()`가 24개 직업 스킬 id별로 전용 연출을 만든다: 검무 연격(3연 검강), 매화 검기(매화잎), 화랑도(금빛 기둥), 백운 검진(구름 검진), 씨름 메치기(붙잡기+지진), 철퇴 강타(균열), 방패의 벽(돔), 만인지력(지휘 파동), 편전 저격(관통 광선), 각궁 연사(7발 부채), 매의 눈(안광), 산성비(화살비), 작두굿(치유 기운), 방울 흔들기(방울 파동), 신내림(강림 기둥+탈), 씻김무(물결+꽃잎), 부적 폭(부적 5장+화염), 오행진(오행 노드 회전), 결계(결계 돔), 천둥부적(번개 연쇄), 탈춤 분신(탈 3개), 쌍단검 연격(교차 참격), 표독(독기), 그림자 습격(그림자 손아귀+대형 참격).
- 이펙트는 `G.fx`에 `v2:true`로 들어가 `drawV2Fx()`가 그린다(밝은 지면에서도 보이도록 두꺼운 반투명 겹침 발광 사용, 그림자 블러는 쓰지 않음 → 60fps 유지).
- 스킬명 콜아웃: 쿨 13초 이상은 크게, 9초 이상은 작게. 캔버스에 영웅 머리 위로 떠오르며 그려져 HUD와 겹치지 않는다. 보스 패턴(원한의 탄막·분노의 돌진·망자의 소환·원혼의 장판)도 작게 표시.
- 영력(MP) 자원 추가: 스킬 사용 시 소모, 초당 회복. HUD 체력바 아래 파란 게이지.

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
`localStorage['sinsi_rpg_v1']` — 직업/성별/이름/레벨/경험/엽전/강화/음식버프/절기/낮밤/해금한 신수/씻김/시련/작전/설정 +
v2: `stats{str,dex,vit,ene}`, `statPts`, `items[]`, `equip{10부위}`, `autoLoot`, `uidSeq`.
visibilitychange·pagehide·레벨업·구매·지역 이동·보스 클리어·장비 장착/판매·루팅 시 저장.

## 테스트 훅
`window.__SN` — `ready() scene() state() dom() dbg() sprites() draws() start(cls,gender,name) enter(mode,region) night(v) boss() killBoss() tactic(t) attack() skill(i) spawnNear(id,stun) spawnAt(id,dx,dy,stun) mobList() hitTest() skillTest(i) resetCds() god(v) auto(v) speed(n) forge() food(i) wrestle.open/jump/press termNext() regionUnlocked(i) modal.open/close exit() save() load() quiet(v)` +
v2: `char(tab) closeChar() tab(t) select(uid) selectSlot(key) derived() attrs() addStat(k,n) autoStats() resetStats() setLevel(n) giveItem(slot,rar,ilvl) fillBag(n) bagList() equip(uid,key) unequip(key) gear() sell(uid) junk() autoEquip() dropLoot(kind,dist) lootList() autoLoot(v) motion() callout() skillInfo() mp() fxCount() craft(slot) craftCost() pause(v)`

검증 스크립트: `tools/sinsi_verify.py`, 스크린샷: `tools/sinsi_final_shots.py` (LD_LIBRARY_PATH=/workspace/tmp/sysroot 필요).
