# 펭귄 교실 — 7마리 (퍼디 + 버디 + 일반 펭귄 5)

- **날짜:** 2026-08-01
- **모델/비율/해상도:** `nano_banana_pro` / 16:9 / 1k
- **Element:** 퍼디 `936ed1d2-6a94-484f-98ec-81024a45bf1d`, 버디 `3b6f0a26-c119-4de0-8b56-f2fc3ea49e06`
- **결과 (최종 v2):** https://d8j0ntlcm91z4.cloudfront.net/user_38MaNh96Smyi1FtCZ8XdVmX0EMN/hf_20260801_113713_d81f4d54-ec26-4719-8ece-35e76b806417.png
- **1차 (실패, 6마리):** https://d8j0ntlcm91z4.cloudfront.net/user_38MaNh96Smyi1FtCZ8XdVmX0EMN/hf_20260801_113419_a56412a0-2546-4ba5-82e2-8cb85bc4dfd7.png
- **크레딧:** 2회 생성 × 2 = 총 4 크레딧

## 한국어 요청 원문

> 퍼디, 버디, 그리고 스카프를 안하는 퍼디 캐릭터를 활용한 일반 펭귄 5파밀까지 총 7마리 펭귄 캐릭터가 등장하는 교실 풍경, 가로형 이미지, 1K

## 시행착오 메모 (중요)

### 1차 실패 — 인원수 6마리
"두 줄 x 세 개 책상에 여섯 마리가 앉아 있다"처럼 **집합으로만 서술하면 모델이 책상을 비운다.**
1차 결과는 책상 두 개가 비고 일반 펭귄이 4마리만 나와 총 6마리가 됐다.
Critical conditions에 `EXACTLY 7 penguins`를 적어도 막지 못했다.

### 2차 해결 — 좌석표(seating chart)로 1:1 지정
`## Seating chart — count them out, one penguin per desk` 섹션을 만들고
**책상 하나마다 누가 앉는지 한 줄씩 개별 지정**했다. 각 줄에 포즈까지 달아 클론 방지.

```
- FRONT ROW, LEFT desk: BUDDY, the small light-gray fluffy chick — the smallest penguin in the room.
- FRONT ROW, MIDDLE desk: plain penguin #1, leaning forward over the desk with a wide grin.
- FRONT ROW, RIGHT desk: plain penguin #2, one flipper raised high to answer.
- BACK ROW, LEFT desk: plain penguin #3, head tilted, curious.
- BACK ROW, MIDDLE desk: plain penguin #4, both flippers flat on the desktop, quietly attentive.
- BACK ROW, RIGHT desk: plain penguin #5, smiling and looking up at FIRDY.

Six seated penguins + FIRDY standing at the board = SEVEN penguins total in the image.
```

추가로 Critical conditions 2번 + Negative에 **빈자리 차단**을 이중 기재:
`empty desk, empty chair, unoccupied seat, vacant desk, missing student, large empty floor gap`

### 기타
- 미등록 "일반 펭귄"은 퍼디 블록을 그대로 복사하고 **반다나 문장만 삭제 + 목 노출 강조**로 만든다.
  (`They wear NO bandana, NO scarf, NO collar, NO neckwear ... completely bare necks`)
- 퍼디 Element가 바인딩돼 있어도 일반 펭귄에게 반다나가 번지지 않았다. Negative의
  `plain penguins wearing bandanas, bandana on classmates`가 유효했다.
- MCP 응답의 `model` 필드는 `nano_banana_2`로 찍히지만 `display_name`은 `Nano Banana Pro`다. 정상.

## 최종 영문 프롬프트 (v2)

```
<<<936ed1d2-6a94-484f-98ec-81024a45bf1d>>> <<<3b6f0a26-c119-4de0-8b56-f2fc3ea49e06>>> # Penguin Classroom — SEVEN penguins, every desk occupied

## Scene
A cozy little classroom for penguins, seen from the back-right of the room. FIRDY stands at the FRONT on the wooden floor beside a large green chalkboard, one flipper raised as he teaches — he is the ONLY penguin wearing a light-blue bandana. In front of him there are EXACTLY SIX small wooden desks, arranged in two rows of three, and EVERY SINGLE DESK HAS A PENGUIN SITTING AT IT. There is no empty desk and no empty chair anywhere in the room.

## Seating chart — count them out, one penguin per desk
- FRONT ROW, LEFT desk: BUDDY, the small light-gray fluffy chick — the smallest penguin in the room.
- FRONT ROW, MIDDLE desk: plain penguin #1, leaning forward over the desk with a wide grin.
- FRONT ROW, RIGHT desk: plain penguin #2, one flipper raised high to answer.
- BACK ROW, LEFT desk: plain penguin #3, head tilted, curious.
- BACK ROW, MIDDLE desk: plain penguin #4, both flippers flat on the desktop, quietly attentive.
- BACK ROW, RIGHT desk: plain penguin #5, smiling and looking up at FIRDY.

Six seated penguins + FIRDY standing at the board = SEVEN penguins total in the image.

## Cast — EXACTLY these 7 penguins, no one else
No humans, no other animals, no background bystanders, no eighth penguin.

**FIRDY (first-penguin character, the teacher, standing at the board):** plump rounded penguin with dark chocolate-brown to near-black fur on the head, back, and flipper wings, and a large creamy-white fur chest and belly. White face patches surround the eyes, meeting above a small golden-yellow beak. Big glossy dark eyes with two small white highlights each. **Wears a light-blue triangular bandana knotted at the neck, the knot sitting on his right side with the fabric point hanging down over his white chest.** Golden-yellow webbed feet with three rounded toes. Brushed soft-fur texture, soft-matte plush 3D render. Expression: warm, confident, encouraging smile. He is the LARGEST penguin in the room.

**BUDDY (baby penguin chick, front-row left desk):** small round fluffy penguin chick covered entirely in soft light-gray down fur with a visible brushed-fur texture. Charcoal-gray hood of darker down covers the top of the head and runs down the back, framing a large oval WHITE face mask around the eyes and cheeks. Tiny short gray beak. Big glossy black dome eyes with two small white highlights each. Egg-shaped chubby body with short stubby gray flipper wings, small pale-gray webbed feet. NO clothing, NO accessories, NO neckwear. Expression: wide curious eyes and a tiny happy smile. **BUDDY is noticeably SMALLER than every other penguin — his total height is only about 55-60% of FIRDY's, and he is visibly shorter and rounder than the five plain penguins seated around him.**

**THE 5 PLAIN PENGUINS (classmates #1-#5):** five penguins built EXACTLY like FIRDY — the same plump rounded body, dark chocolate-brown to near-black fur on the head, back and flipper wings, a large creamy-white fur chest and belly, white face patches around the eyes meeting above a small golden-yellow beak, big glossy dark eyes with two small white highlights each, golden-yellow webbed feet with three rounded toes, brushed soft-fur texture, soft-matte plush 3D render. **They wear NO bandana, NO scarf, NO collar, NO neckwear and NO accessories of any kind — their necks are completely bare.** Their colours and markings are identical to one another; only their poses and expressions differ, as listed in the seating chart, so they do not read as copy-pasted clones. They are slightly smaller than FIRDY but clearly bigger than BUDDY.

## Environment
A warm, tidy penguin classroom. Behind FIRDY, a large green chalkboard carries a few loose white chalk doodles of a fish and a curling wave — sketchy drawings only, with NO words, NO letters and NO numbers anywhere. Six small wooden desks and chairs scaled for penguins, each with a sheet of blank paper and stubby crayons on top. Warm wooden floor and wooden wall panelling. A window on the left lets in soft daylight over a snowy landscape outside. A low shelf with books and a small potted plant along the right wall. Cozy, calm, uncluttered.

## Camera / Composition
Stable, balanced, eye-level WIDE HORIZONTAL shot from the back-right of the classroom, angled so FIRDY at the chalkboard AND the faces of all six seated students are clearly visible at once — the students are seen in three-quarter view, not from behind. Pull the two rows of desks close together and fill the floor so there is no large empty gap in the middle of the frame. All 7 penguins fully framed and grounded, none cut off by the frame edge, none heavily overlapping another.

## Style
Soft-matte plush 3D character render, brushed soft-fur texture, smooth rounded volumes, studio-soft global illumination, gentle warm shadows, high detail, clean and steady composition, no harsh contrast.

## Critical conditions (must all hold)
1. EXACTLY 7 penguins are visible — 1 standing (FIRDY) + 6 seated (BUDDY + 5 plain penguins). Not 6, not 8. Count the seated penguins: there must be SIX of them.
2. EVERY desk and every chair is occupied by a penguin. NO empty desk, NO empty chair, NO unoccupied seat anywhere in the frame.
3. ONLY FIRDY wears the light-blue triangular bandana. The 5 plain penguins and BUDDY have completely bare necks with no neckwear whatsoever.
4. BUDDY is the only light-gray fluffy chick, with a gray beak and gray feet and no accessories, and he is clearly the SMALLEST penguin in the room.
5. The 5 plain penguins share FIRDY's exact colouring — dark brown back, creamy-white chest, golden-yellow beak and feet — and differ from FIRDY ONLY by having no bandana.
6. All penguin eyes are big glossy black dome eyes with TWO small white highlights each — never flat matte human-style eyes.
7. No legible text anywhere: the chalkboard shows only chalk doodles, the papers on the desks are blank or faintly scribbled.
8. Everyone is grounded: FIRDY stands on the floor, all six students sit properly on chairs behind their desks. Nobody stands or sits on top of a desk.

## Negative
empty desk, empty chair, unoccupied seat, vacant desk, missing student, only six penguins, only five penguins, only four seated penguins, large empty floor gap, extra characters, eighth penguin, additional penguins, duplicated characters, identical cloned penguins, humans, other animals, background bystanders, BUDDY and FIRDY swapped, BUDDY wearing bandana, plain penguins wearing bandanas, scarf, bandana on classmates, collar, neckwear on classmates, missing bandana on FIRDY, scarf instead of bandana, wrong bandana color, BUDDY as tall as FIRDY, BUDDY same size as classmates, BUDDY too tiny, BUDDY at foot level, BUDDY pushed to background, forced perspective, adult penguin proportions for BUDDY, tall body, slim proportions, black and white penguin, sharp black tuxedo pattern, yellow beak on BUDDY, orange feet on BUDDY, gray beak on FIRDY, black feet on FIRDY, slim penguin, realistic penguin, photorealistic animals, matte oval human eyes, single eye highlight, detailed eyes, realistic eyes, inconsistent eye style, penguin standing on desk, character on desk, floating characters, cropped characters, unstable composition, tilted framing, scattered layout, distorted faces, wrong proportions, text on chalkboard, letters, words, numbers, writing, text watermark, logo, cluttered background, harsh lighting, low quality, jpeg artifacts
```
