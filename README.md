# recall-gym
Recall Gym is a free memory training game with five short workouts: Echo, Digit span, What's missing?, Word recall, and Pairs. Earn points, build combos, rank up from Novice to Legend, and keep a daily streak.
## 🎮 Quick Brain Games

**Two free, single-file puzzle games that run in any browser. No download, no account, no ads.**

| Game | What it is | Play |
| --- | --- | --- |
| ⏱️ **60-Second Guess** | A chat-style speed puzzle game | [Play](https://murphy6666.github.io/60-second-guess/) |
| 🧠 **Recall Gym** | Five short workouts for working memory | [Play](https://murphy6666.github.io/60-second-guess/recall-gym.html) |

---

## ⏱️ 60-Second Guess

A bot sends you a puzzle in a messaging-style thread. You have 60 seconds to answer, and every second left is a point. A daily round gives everyone the same five puzzles, so scores are easy to compare in group chats.

**How to play**

1. Read the puzzle: an unscrambled word, a riddle, a number sequence, quick math, or an emoji clue.
2. Type your answer and press **Send** before the timer bar runs out.
3. Build a streak for bonus points, and use **Hint** if you're stuck (costs 5 seconds).
4. Tap **Challenge a friend** to copy your score and a link to share.

**Features:** daily round, endless generated practice rounds, streak bonuses, saved best score, dark mode, and a native share button on phones.

---

## 🧠 Recall Gym

Short, rewarding workouts for working memory. Five minutes a day is plenty.

| Workout | Goal |
| --- | --- |
| **Echo** | Watch tiles light up, then repeat the order. Every fourth level you tap in reverse. |
| **Digit span** | Memorise a number, then type it as shown, backwards, sorted, or with 1 added to every digit. |
| **What's missing?** | Spot the picture that vanished, or the one that is new. |
| **Word recall** | Memorise random words, then type them back in any order or in exact order. |
| **Pairs** | Flip cards to find every matching pair with a limited number of mistakes. |

**Keeps you coming back**

- Points and combos for correct answers in a row
- XP and ranks from Novice up to Legend
- A daily goal of three rounds, with a bonus when you hit it
- A day streak, best levels for each workout, sound effects, and light haptics on phones
- A gentle break reminder after a long session

> Recall Gym is for fun and mental exercise. It is not a medical treatment and isn't proven to prevent memory decline. If memory problems worry you, talk to a doctor.

---

## Run it locally

Each game is one HTML file with no dependencies.

1. Download `index.html` (60-Second Guess) or `recall-gym.html` (Recall Gym).
2. Open the file in any browser.

## Host it on GitHub Pages

1. Put both files in the root of a public repository.
2. Go to **Settings → Pages**.
3. Set **Source** to **Deploy from a branch**, then choose `main` and `/ (root)`, and save.
4. Your games go live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Customize

- **60-Second Guess** (`index.html`): add riddles to `PUZZLES`, words to `WORDS`, and change `LIMIT` (seconds per puzzle) or `ROUND` (puzzles per round).
- **Recall Gym** (`recall-gym.html`): add pictures to `PIC`, words to `WORDS`, and ranks to `RANKS`.

## Limitations

- Scores, streaks, and XP are saved in your browser only. There are no shared leaderboards yet.
- Answers are visible in the page source, so these games aren't built for prizes.
- These are web games, not WhatsApp bots.

## Roadmap

- Group leaderboards
- Bigger word and picture banks, and themed packs
- Achievement badges and weekly challenges
- A WhatsApp bot version

## License

MIT. Use it, change it, and make it your own.
