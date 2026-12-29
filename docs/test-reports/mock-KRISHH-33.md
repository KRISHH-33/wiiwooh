# /dev/mock test report

- Tester: @KRISHH-33

## Bug 1: pressing F or T again does not start a new round

**Steps:** Open `/dev/mock`, press `F`, wait for the round to end, press `F` again. Repeat with `T`.
**Expected:** A new 10 second round starts.
**Actual:** The finished round stays on screen. Only the "round ended" text clears. You must switch scene (for example `P`, then `F`).


## Bug 2: "TIME'S UP!" does not move when the window is resized

**Steps:** Press `F`, wait for the round to end, make the window much narrower.
**Expected:** The text stays centred.
**Actual:** It stays at the old position and can be cut off.

## Bug 3: Target Rush declares a tie between players who did not score

**Steps:** Press `T`. As P1, shoot only a penalty target. Do nothing as P2 to P4. Wait for the round to end.
**Expected:** No winner, since nobody scored points.
**Actual:** The banner says "P2 + P3 + P4 tie!".

## Bug 4: the MOCK panel covers the timer

**Steps:** Open `/dev/mock` in a narrow window (about 960 px wide or less), press `F` or `T`.
**Expected:** The timer is fully visible.
**Actual:** The panel overlaps the timer, more so after a round ends and the results text widens it.

## Bug 5: Target Rush counts shots outside the visible target

**Steps:** Press `T`. Click just outside the visible edge of a target.
**Expected:** A miss.
**Actual:** TODO (the code suggests it counts as a hit: the hit circle is 1.15x the sprite image, but the art fills only about 75% of it)

## Other checks

- [ ] Fruit Slash: 1, 2 and 3 fruit in one swing give 10, 30 and 50
- [ ] Fruit Slash: a bomb takes 30, including from a score of 0
- [ ] Target Rush: normal +10, bonus +30, penalty -15
- [ ] Keys 1 to 4 score for the selected player
- [ ] Nothing can be scored after the timer ends
- [ ] Resizing during a round keeps targets and score cards usable
