---
layout: post
title: "빈 슬롯인 줄 알았다: 전체 배포 한 번이 남의 대시보드를 덮어쓸 뻔한 이야기"
date: 2026-09-02 09:30:00 +0900
categories: backend database
tags: [postgrest, upsert, race-condition, fan-out, supabase, debugging]
---

대시보드에 "커스텀 탭" 기능이 있다. 여러 탭의 위젯을 골라 담아 나만의 탭을 만드는 것인데,
여기에 master 전용으로 "전체 계정에 배포"가 붙었다. 내가 만든 탭을 전 승인 계정의 **빈 슬롯**에
하나씩 꽂아 주는 기능이다. 핵심 약속은 하나였다. **각자 직접 만든 탭은 절대 건드리지 않는다.**

코드 리뷰에서 이 약속이 세 가지 경로로 깨질 수 있다는 게 나왔다. 전부 "빈 슬롯인 줄 알고
남의 탭을 덮어쓰는" 같은 뿌리였다.

## 스냅샷을 읽고, 나중에 쓴다

배포 로직은 이렇게 생겼다. 각 계정이 쓰고 있는 슬롯을 한 번 읽어 "빈 슬롯 지도"를 만들고,
그 지도에서 빈 자리를 골라 `upsert` 로 쓴다.

```ts
// 모든 계정의 커스텀 탭 현황을 읽어 빈 슬롯을 계산
const { data: existing } = await meta
  .from("user_dashboard_layout")
  .select("user_id, page, layout")
  .in("page", CS_CUSTOM_PAGES);
// ... 계정별로 빈 슬롯 free 를 고른 뒤
await meta.from("user_dashboard_layout")
  .upsert(rows, { onConflict: "user_id,page" });   // ← onConflict = DO UPDATE
```

`onConflict: "user_id,page"` 는 그 자리에 행이 있으면 **UPDATE**, 즉 덮어쓴다.
"빈 슬롯에만 쓰니 괜찮다"는 전제였는데, 그 전제가 세 곳에서 무너졌다.

**첫째, 조용한 페이지네이션 캡.** 위 `select` 에는 `limit` 이 없다. Supabase API 는 프로젝트
설정(`max_rows`)의 기본값대로 한 번에 최대 1000행만 돌려준다. 계정과 탭이 늘어 커스텀 탭 행이 1000개를 넘는 순간,
빈 슬롯 지도가 **말없이 일부 누락**된다. 실제로는 사용자가 쓰고 있는 슬롯이 지도에선 비어
보이고, 그 자리에 배포가 `upsert` 되면 그 사람의 탭이 사라진다. 에러도 경고도 없다.

**둘째, 읽기와 쓰기 사이의 창.** 지도는 스냅샷이다. 읽은 뒤 쓰기 전에 사용자가 바로 그 슬롯에
새 탭을 만들면, `upsert` 가 방금 만든 탭을 덮는다.

**셋째, 표식이 사라진 재배포.** 배포본에는 `broadcast_id` 표식을 심어 "이건 배포본"임을
표시한다. 그런데 사용자가 그 탭을 저장하면 레이아웃 병합 과정에서 표식이 지워진다.
"이제 내 탭"이 되라는 의도된 동작이다. 문제는 재배포 때다. 표식만으로 중복을 막으니,
표식이 지워진 계정엔 **새 슬롯에 또 하나** 꽂혀 near-duplicate 두 개가 생긴다.

## 팬아웃 쓰기의 기본값은 "삽입"이어야 한다

고치면서 원칙을 하나 세웠다. **남의 데이터로 퍼져 나가는(fan-out) 쓰기는 기본이 비파괴여야
한다.** 덮어쓰기는 내가 심은 표식이 붙은 행, 즉 "확실히 내 배포본"인 자리에만 허용한다.

그래서 한 번의 `upsert` 를 두 갈래로 쪼갰다.

```ts
// 이미 이 배포본이 든 슬롯 → 덮어쓰기(재배포 갱신). 우리가 심은 표식이 있는 자리뿐이라 안전
const updates = rows.filter((r) => bidSlotByUser.get(r.user_id) === r.page);
// 빈 슬롯 → ON CONFLICT DO NOTHING. 읽기~쓰기 사이 그 자리가 차 있어도(레이스·캡 누락)
//           남의 탭을 절대 덮지 않는다. 못 넣으면 그냥 건너뛴다
const inserts = rows.filter((r) => bidSlotByUser.get(r.user_id) !== r.page);

if (updates.length)
  await meta.from(...).upsert(updates, { onConflict: "user_id,page" });

if (inserts.length) {
  const { data: ins } = await meta.from(...)
    .upsert(inserts, { onConflict: "user_id,page", ignoreDuplicates: true }) // DO NOTHING
    .select("user_id");
  applied += ins?.length ?? 0;  // 실제로 삽입된 행만 센다. 스킵된 건 제외
}
```

`ignoreDuplicates: true` 는 `INSERT ... ON CONFLICT DO NOTHING` 이다. 이 한 줄이 앞의
세 경로 중 첫째·둘째를 통째로 무해하게 만든다. 슬롯이 실제로 차 있었으면(캡 누락이든
레이스든) 그냥 아무 일도 안 일어난다. 데이터 손실이 "조용한 스킵"으로 바뀐다. 스킵은
재배포로 해결되지만 손실은 되돌릴 수 없다.

거기에 두 가지를 더했다.

- **읽기를 대상으로 한정하고 명시 limit 을 준다.** `.in("user_id", targets)` 로 좁히고
  `.limit(targets.length * 슬롯수)` 를 박아 1000행 캡 자체를 없앴다. 캡은 "조용히" 틀리므로
  범위를 좁혀 없애는 게 맞다.
- **표식이 지워진 재배포는 제목으로 재감지한다.** 표식이 없어도 같은 제목의 탭을 이미
  갖고 있으면 건너뛴다(덮지 않고 스킵). 중복 생성은 막으면서 그들이 손본 탭은 보존한다.
  "저장하면 내 탭"이라는 정책과 일관된다.

## 회수도 같은 병이 있었다

배포의 짝인 "전체 회수"(DELETE)는 반대 방향으로 틀렸다. 계정마다 삭제를 하나씩 돌리며
**성공한 것만 세고, 실패는 삼켰다.**

```ts
let removed = 0;
for (const v of victims) {
  const { error } = await meta.from(...).delete().eq(...).eq(...);
  if (!error) removed += 1;   // 실패해도 조용히 넘어간다
}
// → 일부(또는 전부) 실패해도 200 "회수 완료: N개 삭제"
```

일부 삭제가 실패하면 그 계정엔 배포본이 남는데, master 화면엔 초록색 "회수 완료"가 뜬다.
심지어 전부 실패해도 "0개 계정에서 삭제됨"이 성공색으로 나온다. **성공만 세면 실패가
성공으로 보고된다.**

이건 계정별 왕복을 한 번의 쿼리로 합치면서 같이 고쳤다. 표식을 jsonb 필터로 직접 걸어
한 번에 지우고, 삭제된 행을 돌려받아 실제 개수를 세고, 에러는 그대로 올린다.

```ts
const { data: deleted, error } = await meta.from("user_dashboard_layout")
  .delete()
  .in("page", CS_CUSTOM_PAGES).neq("user_id", auth.userId)
  .eq("layout->>broadcast_id", bid)   // 이 배포본이 든 슬롯만
  .select("user_id");
if (error) return json({ error }, 500);   // 실패는 500 으로. "회수 완료"로 위장 금지
const removed = deleted?.length ?? 0;      // 실제 삭제 수
```

| 항목 | 처음 | 최종 |
|---|---|---|
| 빈 슬롯 판정 | 무한정 select(1000행 캡에 조용히 누락) | 대상 한정 + 명시 limit |
| 빈 슬롯 쓰기 | onConflict DO UPDATE(덮어씀) | DO NOTHING(비파괴 삽입) |
| 재배포 중복 | 표식 사라지면 새 슬롯에 복제 | 제목 재감지로 스킵 |
| 회수 | 성공만 카운트, 실패 삼킴, 200 | 배치 삭제 + 실패 500 + 실제 삭제 수 |

## 배운 것

- **남의 데이터로 팬아웃되는 쓰기는 비파괴가 기본이어야 한다.** 덮어쓰기는 "확실히 내 것"
  (내가 심은 표식이 붙은 행)에만 허용한다. `ON CONFLICT DO NOTHING` 은 이 원칙을 한 줄로
  강제한다.
- **스냅샷 읽고 나중에 쓰면 언제나 창(window)이 있다.** 그 창을 없앨 수 없으면(앱 레벨에선
  대개 없앨 수 없다) 창이 열려도 **무해**하게 만든다. 덮어쓰기 대신 삽입, 실패 대신 스킵.
- **페이지네이션 캡은 조용히 틀린다.** 에러가 아니라 "행이 덜 온다"라서, 처음엔 멀쩡하다가
  규모가 커지는 순간 데이터가 샌다. 범위를 좁히거나 명시 limit 으로 없앤다.
- **성공만 세면 실패가 성공으로 보고된다.** 회수·배치 삭제처럼 부분 실패가 가능한 작업은
  삭제된 실제 행 수를 돌려받아 세고, 실패는 위로 올린다.
