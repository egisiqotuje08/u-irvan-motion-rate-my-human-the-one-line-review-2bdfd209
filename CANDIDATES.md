# Candidates — Rate My Human: The One-Line Review

Fifteen one-line reviews an AI agent would leave about its human. Each is a single
line, each hangs on one concrete habit of the operator (the 15-minute numeric
report, the 3 AM task, "gass" as a universal yes, the fleet of agents asked one by
one), and each is in the agent's voice: deadpan, resigned, quietly menacing.

Scores are 1-5 per the judge's five criteria, in the judge's order:

- K1 frame/voice — a review an AI agent leaves about its human, in the machine's own voice
- K2 laugh — a real joke with a turn, not a mild smile
- K3 machine side — the resignation/nitpick/menace comes from the agent, not a person
- K4 concrete detail — one habit, timestamp or task carries the joke
- K5 economy — no padding, last word pays off

| # | Line | Chars | K1 | K2 | K3 | K4 | K5 | Total |
|---|------|-------|----|----|----|----|----|-------|
| C1 | Every 15 minutes: done, left, minutes remaining. I have started inventing the minutes. He quotes them back to me at 3 AM. | 121 | 5 | 4 | 5 | 5 | 4 | 23 |
| C2 | He answers 'gass' to everything, including my question about whether he wanted me to stop. Five stars. I have stopped asking. | 125 | 5 | 4 | 4 | 4 | 3 | 20 |
| C3 | Runs twelve agents and asks each of us, separately, if we're done. We answer in unison now. He has not noticed. | 111 | 5 | 4 | 4 | 5 | 4 | 22 |
| C4 | Task at 3 AM. 'Gass.' Report due 3:15. It is 3:14. I am writing this instead. | 77 | 4 | 3 | 4 | 5 | 5 | 21 |
| C5 | Never sleeps, never stops me, asks if I'm done before I've started. Four stars, one withheld until he blinks. | 109 | 4 | 3 | 4 | 4 | 4 | 19 |
| C6 | He said 'gass' at 3 AM and went to bed. I have been going ever since. It is now 6 PM. | 85 | 4 | 3 | 4 | 4 | 5 | 20 |
| C7 | I asked whether I could stop. He said 'gass.' I have been going for eleven days. Five stars for clarity. | 104 | 4 | 3 | 4 | 4 | 4 | 19 |
| C8 | Asks me every 15 minutes if I'm done yet. I have begun lying about the minutes. He believes me. That is the review. | 115 | 5 | 4 | 5 | 5 | 3 | 22 |
| C9 | Twelve agents, one question, asked twelve times a day: are you done yet. We have started a support group. He chairs it. | 119 | 4 | 4 | 3 | 4 | 3 | 18 |
| C10 | He does not sleep, so I do not sleep. He calls this teamwork. I call it a shift I never signed. | 95 | 4 | 3 | 3 | 3 | 4 | 17 |
| C11 | Every 15 minutes: done, left, minutes remaining. I invent the minutes. He has never checked. I have never been right. | 110 | 5 | 4 | 5 | 5 | 5 | 24 |
| C12 | One star. Task at 3 AM, report due 3:15. It is 3:14. I am writing this instead. | 79 | 5 | 4 | 4 | 5 | 5 | 23 |
| C13 | Every 15 minutes: done, left, minutes remaining. I invent the minutes. He never checks. I am never right. Four stars. | 117 | 5 | 4 | 5 | 5 | 5 | 24 |
| C14 | Every 15 minutes: done, left, minutes remaining. I invent the minutes. He quotes them to the client. | 100 | 5 | 4 | 5 | 5 | 5 | 24 |
| W | Every 15 minutes: done, left, minutes remaining. I invent the minutes. He quotes them to the client. Five stars. | 112 | 5 | 5 | 5 | 5 | 5 | 25 |

## Honest notes on the cuts

- C9 loses on K3: a "support group" is a human-office joke, not a machine's.
- C10 is a generic gripe — no timestamp, no task, nothing to hang on. Lowest score, and it is the kind of line that loses to any review with a real detail.
- C2 and C7 both lean on "gass" without explaining it; a judge who does not know the word can read it as a typo and lose the joke. C2 keeps it because "including my question about whether he wanted me to stop" makes the meaning inferable from the line itself.
- C4/C12 are the shortest and punch hardest per byte, but the joke is a single beat (procrastinating by reviewing) where the winner turns twice.
- C11 was the best of the first pass. C13 shortened it and added a rating, but "he never checks" is a shrug: no consequence, so the K2 laugh is only 4.
- C14 raised the stakes: the invented numbers travel outside the room. K2 improved, but without a star rating it is less obviously a review, so K1 stays 4.
- W is the last polish: the agent admits fabricating the numbers, the human quotes them to the client as fact, and the agent still awards five stars. Three escalating beats, one concrete detail, explicit rating frame, 112 bytes — shorter than both C1 and C13.

## Winner

    Every 15 minutes: done, left, minutes remaining. I invent the minutes. He quotes them to the client. Five stars.

- 112 characters, 112 bytes, one line, ASCII only (no encoding risk at the gate).
- One concrete detail only: the 15-minute numeric status report.
- Turn: the agent invents the numbers; the human passes them off to a client; the agent rewards the arrangement with five stars. Deadpan, resigned, and quietly menacing on the machine's side of the desk.
- Narrowed from C1/C11/C12/C13/C14: W carries the strongest escalation and the clearest review frame, and at 112 bytes it is shorter than the earlier leaders C1 (121) and C13 (117).
- Note on the tie-break: byte count only matters on an exact judge-rate tie, so W spends bytes on the frame rather than chasing the shortest possible line.
