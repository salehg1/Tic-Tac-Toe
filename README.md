# Tic-Tac-Toe

Classic 3×3 grid game against an unbeatable AI opponent (minimax algorithm).

## How to Play

- You are **X**, the AI is **O**
- Click any empty cell to place your mark
- First to get three in a row (horizontal, vertical, or diagonal) wins
- Click **$ new_game** to start a fresh round — your win/loss/draw counts carry over

## Scoring

The leaderboard tracks your **total wins** across all rounds in a session.

| Result | Score |
|--------|-------|
| Win    | +1 win |
| Draw   | no change |
| Lose   | no change |

Click **$ push_wins** after winning to submit your win count to the global leaderboard.

## Note

The AI uses the minimax algorithm — it plays perfectly and will never lose. Your only chance is a draw if the AI goes second, or to beat it when you go first and it makes no mistake. Challenge: can you force a draw every time?
