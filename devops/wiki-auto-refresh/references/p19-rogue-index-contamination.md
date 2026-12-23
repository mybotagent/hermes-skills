# P19 — 외부 프로세스에 의한 index.md 서브모듈 항목 오염 (참조 문서)

> SKILL.md 본문에서 100K 한도 관리를 위해 분리한 상세 pitfall 문서.
> 2026-07-28 ~ 2026-12-22 실행 로그와 실제 사례를 포함한다.

### P19. 외부 프로세스에 의한 index.md 서브모듈 항목 오염 (2026-07-28 추가)

**증상:** `git status`에 M index.md + untracked infra 파일들이 보이는데, index.md 하단을 보면 `- [Subagents Library Hub](subagents-library/...)`, `- [2026 07 07 ...](logs/...)` 같은 항목이 `— 자동 추가 (YYYY-MM-DD)` 레이블과 함께 50개 이상 대량으로 추가되어 있음.

**원인:** `self_hermes.py` 또는 다른 자동화 프로세스가 `index.md`에 서브모듈(`logs/`, `subagents-library/`)의 모든 파일을 스캔해 등록함. 서브모듈은 별도 레포이므로 wiki index에 등록하지 않는다는 원칙을 위반.

**탐지 기준:**
1. index.md 하단에 `— 자동 추가 (YYYY-MM-DD)` 패턴이 있으면 P19 의심
2. `logs/` 또는 `subagents-library/` 경로가 index.md 내 markdown link에 포함되어 있으면 P19
3. P19가 index.md를 오염시킨 동시에 P18(`|- ` pipe corruption)도 `infra/cron-jobs.md`에서 발생할 가능성 높음 — **P18 검사와 P19 검사를 동시에 수행할 것**
4. **git status clean ≠ index.md clean (2026-08-10)**: 오염분이 무관 커밋(weekly cleanup 등)에 편승해 committed되면 `git status -sb`가 깨끗해 보임. working tree가 clean이어도 **`git show HEAD:index.md | grep -c '자동 추가'` 로 HEAD 직접 검사 필수** (clean인데 오염 = committed 변형).
5. **index-md-audit.py dead link 집중 패턴**: dead link가 전부 `logs/`, `subagents-library/` 경로에 몰려 있으면 committed P19 의심 (실제 사례 2026-08-10: dead link 56건이 전부 submodule 경로 → grep '자동 추가' 57건 확정).

**처리 (안전 순서):**
```bash
# 1) 오염된 서브모듈 항목 전체 식별
grep -n '자동 추가' ~/.hermes/wiki/index.md

#    2) 서브모듈 경로 블록 제거 (logs/ + subagents-library/)
#    patch 도구로 "서브모듈 블록 시작"부터 "끝"까지 한 번에 제거
#    (P18 주의: old_string에 line number 포함 금지)
#    ⚠ 빠른 경로 (2026-08-04/05 검증): `git diff HEAD -- index.md`가 rogue 추가분
#    외 아무 변경도 없으면 patch 대신 `git restore index.md` (또는
#    `git checkout HEAD -- index.md`)로 working tree 원복 — 50+줄 patch의
#    P18/P20 오염 위험을 회피하고 검증(빈 diff)이 즉시 완료됨.
#    ⚠ committed+clean-status 경로 (2026-08-10 검증): git status가 clean인데 HEAD도
#    오염된 경우(오염분이 무관 커밋에 편승해 push됨) `git restore index.md`는 **오염된
#    HEAD 버전을 복원**하므로 무용. 대신 마지막 깨끗한 커밋에서 복원:
#       (1) `git show <오염 커밋> -- index.md` diff가 rogue 추가분뿐인지 확인
#       (2) `git show <parent>:index.md | grep -c '자동 추가'` = 0 으로 parent 청정 확인
#       (3) `git show <parent>:index.md > index.md` 로 복원 (57줄 patch의 P18/P20 위험 회피)
#    복원 후 rogue 블록에 섞여 있던 실제 파일(예: raw/*.md)은 해당 섹션에 PAT B로 정식 재등록.
#    ⚠ **mixed-state edge case (2026-08-31)**: rogue 제거 전에 정식 수정(예: W35 draft
#    등록)을 이미 patch 적용한 상태일 수 있음. 이때 오염 커밋 diff를 반드시 먼저 확인:
#       - diff = rogue 추가분뿐 (+정식 수정 0) → parent 복원 경로 사용 (안전)
#       - diff에 정식 수정분도 포함됨 → **footer 기준 python truncate**로 rogue만 선택적 삭제.
#         parent 복원 사용 시 정식 수정까지 롤백되므로 사용 금지.
#         ```python
#         lines = open('index.md').readlines()
#         footer_idx = next(i for i, l in enumerate(lines)
#                           if l.strip().startswith('*Managed by Hermes Agent'))
#         open('index.md', 'w').writelines(lines[:footer_idx+1])
#         ```

# 2.5) 복구 검증 — working-tree 전용 오염 vs committed 오염 구분
#      patch 후 git diff HEAD가 빈 결과면 HEAD가 이미 깨끗했던 것.
#      커밋/푸시 불필요 (working-tree 오염만 복구).
#      git diff HEAD에 변경이 남아 있으면 → 커밋 필요.
git diff HEAD -- index.md
# 빈 결과: "P19 working-tree 전용 오염 — 커밋 불필요"
# 변경 있음: "P19 committed 오염 — git add + commit + push 필요"

# 추가: HEAD 상태 확인 (git diff만으로는 submodule pointer 변경 등 간과 가능)
git show HEAD:index.md | tail -3
# "자동 추가" 패턴이 없어야 함. 있으면 HEAD 자체가 오염된 것 → 새 커밋 필요.

# 추가: origin/main 상태도 확인 — committed 오염이 이미 push됐을 수 있음
git show origin/main:index.md | grep -c '자동 추가'
# 0이 아니면 원격에도 오염이 push된 것 → 복구 커밋을 반드시 push.
# 실제 사례(2026-08-03): 07-30/31은 working-tree 전용이었으나, 08-01 오염(56개)이
# weekly cleanup/Linear docs 커밋에 편승해 HEAD와 origin/main 모두에 반영됨
# (`git status -sb`가 [ahead 2]). 복구 시 미푸시 커밋도 함께 push되므로 push 전 상태 확인 필수.

# 3) 같은 실행에서 P18 pipe 오염도 함께 복구
#    ⚠ *.md glob은 root-level만 검사 → --include='*.md'로 서브디렉토리 포함
grep -rn '^|- ' ~/.hermes/wiki/ --include='*.md'
# 발견 시: |- → - 로 치환

# 4) 정상 신규 파일(infra/ 아래 등)은 infra 섹션에 적절히 재등록
#    서브모듈 블록에 섞여 있더라도 제거 대상이 아님
```

**실제 사례 (2026-07-28):** `self_hermes.py` 실행 후:
- index.md: P18 pipe 오염 2줄 (`||- hermes-config-sync`, `||- hermes-management`) + 서브모듈 55개 항목 (logs/ 49개 + subagents-library/ 5개 + self-hermes 1개)
- infra/cron-jobs.md: P18 pipe 오염 2줄 (`||- wiki/index.md`, `||- bfe5821b5e27`)
- 복구: 서브모듈 54개 제거 + self-hermes 항목만 infra 섹션에 정식 이동 + P18 4줄 모두 복구
- commit `b59c603` (5 files, +175/-1)

**실제 사례 (2026-08-03, 5회 연속 재발 — committed 오염):** 07-28~08-03 5일 연속 동일 패턴. 07-30/31은 working-tree 전용이었으나, 08-01 실행분(56개: subagents-library 5 + logs 50 + raw W31 1)이 weekly cleanup/Linear docs 커밋에 편승해 HEAD와 origin/main(d9fe56d) 모두에 반영됨.
- 탐지: index-md-audit dead link 54건이 전부 logs/·subagents-library/ 경로 → P19 의심 → `grep -n '자동 추가' index.md` 56건 확정.
- 복구: rogue 56개 제거 + raw/2026-W31-weekly-recap-draft.md만 raw/ 섹션 정식 재등록(PAT B) + P18 index.md 2건 수정 → commit `ebaec02` (3 files, +7/-61), push `d9fe56d..ebaec02` (미푸시 2건 포함 전량).
- 이후 08-04/08-05에도 동일 패턴 재발 (working-tree 전용) — diff가 rogue 추가분뿐임을 확인 후 `git restore index.md` 빠른 경로로 복구, 커밋 불필요.
- **2026-08-10 (10회 연속, 첫 clean-status committed 사례):** 08-08 오염분(57건: subagents-library 5 + logs 51 + raw W32 1)이 08-09 weekly cleanup 커밋(55a0768)에 편승해 HEAD+origin/main 모두 push됨. `git status` clean이었으나 `git show HEAD:index.md` '자동 추가' 57건으로 탐지. 55a0768의 index.md diff가 rogue 추가분뿐임과 ebaec02 청정(0건)을 확인 후 `git show ebaec02:index.md > index.md`로 parent 복원 + raw/2026-W32-weekly-recap-draft.md만 raw 섹션 PAT B 재등록 → commit `d9c577a` (1 file, +2/-58), push `55a0768..d9c577a`.

**⚠ rogue 건수는 logs 파일 수에 비례한다 (2026-10-23 확인):** 10-18 62건 → 10-22 62건 → 10-23 **63건**. logs/ 서브모듈에 신규 로그 파일이 1개 추가되면 다음 실행의 rogue 수도 반드시 1 증가한다 (신규 로그가 index 스캔 대상에 포함되기 때문). **"이번 주에 rogue가 1건 늘었다"는 것은 이상 징후가 아니라 정상 패턴** — 이전 실행의 로그 등록을 새 index.md 스캔이 다시 잡는 것. 건수 증가만으로 오염 범위를 확대 추측하지 말고, 항상 아래 3단계 판별로 실제 오염 여부부터 확인한다.

**P19 판별 3단계 (매 실행 필수 — 2026-10-23 확립 순서):**
```bash
cd ~/.hermes/wiki
grep -c '자동 추가' index.md                        # 1) working tree
git show HEAD:index.md | grep -c '자동 추가'         # 2) HEAD
git show origin/main:index.md | grep -c '자동 추가'   # 3) 원격
git diff HEAD --stat -- index.md                     # diff가 rogue 추가분뿐인가?
```
- 2)=0, 3)=0, diff가 rogue 추가분뿐 → **working-tree 전용** → `git restore index.md` (커밋 불필요)
- 2)>0 → committed 오염 → 오염 커밋 diff 확인 후 parent 복원 또는 footer truncate 경로 (P19 mixed-state edge case)

**실제 사례 (2026-08-16, 11회 연속 — working-tree 전용 + untracked raw draft 동반):** 08-15 오염분(58건: subagents-library 5 + logs 52 + raw W33 1)이 **uncommitted** 상태로 발견 (08-16 weekly cleanup 실행 중). `git status`: `M index.md` + `?? raw/2026-W33-weekly-recap-draft.md`. 08-08(57건: logs 51)보다 1건 많은 58건 — **로그 파일이 늘어날수록 rogue 수도 같이 늘어남** (logs 51→52).
- **복구 (working-tree 전용)**: 08-10처럼 `git show <parent>:index.md` 복원도 가능했지만, W33 raw/ 섹션 정식 등록 편집이 이미 파일에 patch로 적용된 상태였으므로 **footer 기준 python truncate** 사용 — footer 줄(`*Managed by Hermes Agent...`)을 찾아 그 이후 줄 전부 삭제:
  ```python
  lines = open('index.md').readlines()
  footer_idx = next(i for i, l in enumerate(lines) if l.strip().startswith('*Managed by Hermes Agent'))
  open('index.md', 'w').writelines(lines[:footer_idx+1])
  ```
  `git restore index.md`는 이 경우 **W33 등록 편집까지 되돌리므로 무용** — 진짜 수정분이 섞여 있으면 truncate가 안전한 빠른 경로.
- **⚠ untracked raw draft는 같은 커밋에 포함 필수 (신규 교훈)**: rogue 블록에 섞여 있던 `raw/2026-W33-weekly-recap-draft.md`는 진짜 신규 파일 — index에서 rogue만 지우고 draft 파일을 방치하면 `git status`가 계속 dirty. raw/ 섹션 PAT B로 재등록 + draft 파일까지 `git add` + 같은 커밋에 commit 해야 clean (`git add index.md raw/2026-W33-weekly-recap-draft.md logs`).
- 커밋: hermes-wiki `076bafb` (main, 3 files +30/-2), logs submodule `bc50e2c` (master).
- **⚠ 브랜치 함정 (2026-08-16 실패 사례)**: hermes-wiki에 `git push origin master` 시도 → `error: src refspec master does not match any` (기본 브랜치가 **main**). logs 서브모듈은 **master**. push 전 `git branch --show-current`로 확인.

**실제 사례 (2026-10-26, 29회 연속 — 04:00 auto-sync가 커밋+push까지 완료한 committed 변형):** 10-26 04:00 크론 커밋 `83f4356 auto-sync 2026-10-26 04:00 KST`가 index.md 하단에 rogue 65건을 삽입하고 **push까지 완료**. 3단계 판별에서 working tree / HEAD / origin/main **모두 65건** → 이전 28회(전부 working-tree 전용)와 달리 committed+push 변형. 오염 커밋 diff = rogue 추가분 66줄뿐(정식 수정 0건) → parent `a955615` 청정(0건) 확인 후 `git show a955615:index.md > index.md` parent 복원 경로 적용 (203줄 → 138줄). 복구 후 `solopreneur/freelancing-platforms-comparison.md`가 미등록 상태로 남아 있어 solopreneur/ 섹션에 PAT A 등록. 로그: `2026/2026-10-26-2100.md`, 커밋 logs `5ada149` / parent `fc103d3`.
- **교훈:** "04:00 auto-sync가 커밋만 한다"가 아니라 **push까지 한다**는 게 확인됨. `git status` clean이어도 오염이 origin에 반영돼 있을 수 있으므로 3단계 판별(working/HEAD/origin)을 생략하지 말 것.

**실제 사례 (2026-11-02 / 11-03 / 11-04, 재감염 0건 3일 연속):** 10-30(working-tree 70건) 이후 11-02부터 `자동 추가` 0건이 연속. 3단계 판별에서 working tree / HEAD / origin/main 모두 0, `git diff HEAD --stat -- index.md` 빈 결과, `git stash list` 비어 있음 → **복구 경로 자체가 불필요**. 외부 자동화 프로세스(04:00/05:30 auto-sync)의 index.md 삽입 동작이 실제로 차단된 국면. **재발 배제 아님** — 3단계 판별을 매 실행 독립 수행하는 것만 고수하면 된다 (패턴이 바뀌어도 fast path/parent 복원 경로로 분기 가능).

**실제 사례 (2026-10-28, 31회 연속 — working-tree 전용, rogue 67건):** 10-26(committed) → 10-27(working-tree) → 10-28(working-tree) 3일 연속. 3단계 판별: working tree 67건 / HEAD 0건 / origin/main 0건 → `git diff HEAD --stat -- index.md` = rogue 추가분 68줄뿐(+정식 수정 0건) → `git restore index.md` fast path, **커밋 불필요**. rogue 66→67 증가는 logs 신규 파일 1건 증가분(정상 패턴). audit 5종 전항목 통과(registered 87 = actual 87 / tag Unknown 0 / logs-index broken 0 notref 0). stale 63개 + 날짜 없음 20개(raw immutable). 로그 `2026/2026-10-28-2100.md`, 커밋 logs `103fed4` / parent `72aaeae`.
- **교훈:** 10-26 committed → 10-27/10-28 working-tree 로 변형이 **연속 이틀 이상** 유지될 수 있다. "어제 변형이 X였으니 오늘도 X"로 단정하지 말고 **3단계 판별을 매 실행 독립 수행**할 것. 변형이 같으면 복구 경로도 같으므로(`git restore` fast path) 반복 작업이 오히려 안전.

**실제 사례 (2026-10-27, 30회 연속 — working-tree 전용, `git restore` fast path):** 10-26의 committed 변형 바로 다음 날이 다시 **working-tree 전용**으로 돌아왔음. 3단계 판별: working tree 66건 / HEAD 0건 / origin/main 0건 → `git diff HEAD -- index.md` = rogue 추가분 67줄뿐 → `git restore index.md` fast path로 복구, **커밋 불필요**. rogue 65→66 증가는 logs 신규 파일 1건 증가분(정상 패턴). audit 5종 전항목 통과 + stale 63개(수동 검토 플래그) + auto-fill filled 0/skipped 20(raw). 로그 `2026/2026-10-27-2100.md`, 커밋 logs `f8fcd05` / parent `6e20c22`.
- **교훈:** 같은 오염이 **연속 이틀 서로 다른 변형**으로 나타날 수 있다 (10-26 committed+push → 10-27 working-tree 전용). "어제 committed였으니 오늘도 committed"로 단정하지 말 것 — 3단계 판별은 매 실행 독립적으로 수행해야 한다. 변형이 달라지면 복구 경로도 달라지므로(commit 필요 vs `git restore` fast path) 판별 결과에 따라 분기할 것.

**실제 사례 (2026-10-12, 25회 연속 — hermes-config-sync 재감염):** 10-05 P19 복구(f7eb27d)로 62개 rogue 제거 후 7일 뒤, 10-10 새 오염 62개가 다시 HEAD에 커밋됨. 커밋 로그에서 오염 삽입 커밋: `a341105 hermes-config-sync: 2026-10-10T05:30:53Z (wiki)`, `65cb2d8 hermes-config-sync: 2026-10-11T05:30:20Z (wiki)`. 즉 04:00 + 05:30 daily auto-sync 크론이 rogue를 재삽입하는 사이클. 이것은 weekly cleanup만이 아니라 **매일 2회(04:00 + 05:30) auto-sync도 P19 오염 수단**이 될 수 있음을 입증. Parent(f7eb27d) diff = rogue 추가분뿐(+정식 수정 0) → `git show f7eb27d:index.md > index.md` parent 복원. + `raw/2026-W41` PAT B 등록.

**실제 사례 (2026-08-17, 15회 연속 — 04:00 auto-sync 커밋에 편승한 committed+push 변형):** 08-16 오염분(58건: subagents-library 5 + logs 53)이 08-17 04:00 auto-sync 커밋 `d36d3b3`에 편승해 HEAD+origin/main 모두 push됨. `git status` clean이었으나 `git show HEAD:index.md` '자동 추가' 58건으로 탐지. 주목할 점: 08-16 weekly cleanup `076bafb`가 전날 58줄을 이미 제거·push했는데, **4시간 뒤 04:00 auto-sync가 같은 rogue 블록을 재삽입** — P19는 주간 cleanup뿐 아니라 매일 2회 실행(04:00/21:00) 중 **어느 auto-sync 커밋에도 편승 가능**하다는 첫 사례. 복구는 08-10과 동일한 parent 복원 경로: `git show 076bafb:index.md` 청정(0건) + `d36d3b3` diff가 rogue 추가분뿐(비-rogue 0건) 확인 후 `git show 076bafb:index.md > index.md` → commit `4afdc74` (1 file, -59), push `d36d3b3..4afdc74`. untracked 없음 (W34 draft 미발생, W33은 076bafb에서 이미 등록). **교훈: git log의 최근 커밋(04:00 auto-sync 포함)이 오염 편승 수단이므로, HEAD 검사는 '자동 추가' grep으로 매 실행 필수 — cleanup 커밋만 의심하지 말 것.**

**실제 사례 (2026-08-31, 20회 연속 — 60줄 committed 오염 + mixed state 복구):** 08-31 04:00 커밋(b534dab)이 index.md 하단에 60개 서브모듈 항목을 "자동 추가 (2026-08-30)" 레이블로 삽입. HEAD(b534dab) 60건, parent(a93c1cc) 0건. `git diff HEAD~1 -- index.md` = rogue 추가분 61줄. **주목할 edge case**: rogue 제거 전에 W35 weekly recap draft를 PAT B로 index.md에 등록하는 정식 수정 patch를 이미 적용한 상태. parent 복원(`git show HEAD~1:index.md > index.md`)을 사용하면 rogue 61줄은 제거되지만 W35 등록 patch도 롤백됨. **판단 기준**: 오염 커밋의 diff가 rogue 추가분**뿐**(+정식 수정 0건)일 때만 parent 복원 경로 적용. 정식 수정분이 섞여 있으면 **footer 기준 python truncate**로 rogue만 선택적 삭제:
  ```python
  # footer 이후 모든 줄 삭제 (rogue 블록은 항상 footer 위에 삽입됨)
  lines = open('index.md').readlines()
  footer_idx = next(i for i, l in enumerate(lines) if l.strip().startswith('*Managed by Hermes Agent'))
  open('index.md', 'w').writelines(lines[:footer_idx+1])
  ```
  복구 후 git diff HEAD 확인 — 변경분이 rogue 제거뿐이면 commit 불필요, 정식 수정분도 롤백됐으면 정식 수정을 re-apply 후 commit. 실제 08-31은 parent diff에 rogue 61줄**뿐**(+정식 수정 0)임을 확인 후 parent 복원 사용. 이후 W35 등록 patch re-apply.

**P19와 P18의 연관 관계:** P19가 index.md에 대량 서브모듈 항목을 추가하는 과정에서 `|-` 접두사가 잘못된 줄에 `||-`로 오염됨 (P18). 그리고 같은 실행이 infra/cron-jobs.md에도 P18 오염을 일으킴. 즉 **P19가 원인, P18이 부수 효과**인 경우가 많음. P18 발견 시 항상 P19 검사도 함께 수행.
