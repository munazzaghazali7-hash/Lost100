# Last ₹100: Product Requirements

## Problem
My money runs out before the month ends. In the last week the obvious fix (order in, book a cab, buy new) is the expensive one.

## Idea
A typing game. You have ₹2,000 and 7 days until payday. Each day brings one money problem. Type one way to solve it. The more resourceful (jugaad) your answer, the less it costs. Survive all 7 days.

## Turn
1. Problem appears, 3 seconds to read.
2. 25 seconds to type one answer and press Enter.
3. Accepted answer: its price is printed on your receipt and deducted.
4. Not recognised: the input shakes, try again while time remains. No penalty.
5. Time out: panic purchase, ₹500.

## Tiers
| Tier | Stamp | Cost |
|---|---|---|
| 1 | PAISA PHOOONK | ₹400 |
| 2 | THEEK HAI | ₹250 |
| 3 | SMART | ₹120 |
| 4 | JUGAAD LEGEND | ₹40 |

Win if cash is above 0 after day 7. Score is the cash left.

## Seed answer sheets (tier 1 | 2 | 3 | 4)
1. Get dinner tonight: order online, restaurant | canteen, dhaba | cook maggi, mess | leftovers, langar
2. Get to college: cab | auto | bus, shared auto | walk, borrow cycle
3. Your shoe tore: buy new | buy slippers | cobbler | glue it, borrow a pair
4. Data ran out: unlimited plan | small recharge | hostel wifi | library wifi, offline downloads
5. Friend's birthday: buy a gift, treat | split a gift | bake, cake at room | handwritten letter, make a video
6. Need a textbook: buy new | buy second hand | photocopy | library, borrow from senior
7. Phone charger died: buy original | buy local | repair | borrow roommate's
8. Weekend boredom: movie, mall | cafe | cricket, football | free event, library
9. Clothes for an event: buy new | rent | borrow from friend | restyle own clothes
10. Laundry: laundry service | dry cleaner | washing machine | hand wash

Each run picks 7 of the 10 at random. Expand every sheet to at least 25 answers with aliases (including common Hindi words). I review them before release. Tiers are hand-judged, not live player data, and the game must not claim otherwise.

## Features
Must: the turn above, typo tolerance of one letter, end receipt, replay, and a room that reflects cash left (below ₹1,000 the food goes; below ₹400 the lamp flickers and the fan stops).
Should: copy result as text ("Last ₹100: ₹730 left" plus 7 tier squares), daily seed so everyone gets the same 7, best score.
Out: accounts, backend, AI judging, multiplayer.

## Done when
A first-time player gets it within 10 seconds, can both win and lose, and there are no console errors on phone or desktop.
