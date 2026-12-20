# Codename Pigati

[Open the live board](https://codename-pigati.netlify.app/) · [My portfolio](https://github.com/gagepigati)

I built this word board for family game nights. The person controlling the board sits at the computer, but everyone else needs to read it from across the room. That distance shaped the interface.

## Try it on a TV

1. Open the demo and choose **Full screen**. Check that all 25 words fit without scrolling.
2. Select a card and mark it with a team color.
3. Use **Undo** to reverse the choice. The other cards should stay in place.
4. Choose **New game** to deal another board.

## Design decisions

| Constraint | Design choice |
| --- | --- |
| Players sit far from the screen | A 5 × 5 grid with large, uppercase words |
| One person operates the board for everyone | Manual color selection so the group controls each reveal |
| A mistaken click can disrupt a round | Undo the last selection without restarting |
| The group wants to play again quickly | Randomly select 25 words for the next round |

## Implementation

HTML defines the controls and board. CSS handles the grid and card colors. JavaScript manages word selection, card changes, and undo. I deployed the site on Netlify so players can open it in a browser without installing anything.

## What I'd test next

I'd check whether the longest words fit on smaller displays and whether players can distinguish team assignments without relying on color alone.
