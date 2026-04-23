# 🃏 Trick-Taking Card Game Simulation

## 📖 Overview

In this problem, you will implement a simplified simulation of a 4-player trick-taking card game.

You are expected to design and implement the core classes and game logic yourself.

---

## 🧱 Requirements

Use the following suits and ranks to construct a standard 52-card deck, where 2 is the lowest and A (Ace) is the highest:

```python
suits = ["Hearts", "Diamonds", "Clubs", "Spades"]
ranks = ["2", "3", "4", "5", "6", "7", "8", "9",
         "10", "J", "Q", "K", "A"]
```

## 🧩 Part 1: Dealing Cards

### Objective

Simulate dealing all cards in a standard 52-card deck to 4 players.

### Requirements

- Create a deck using the given suits and ranks.
- Shuffle the deck.
- There are **4 players**.
- Players draw cards **one at a time in order**:
  - Player 1 → Player 2 → Player 3 → Player 4 → repeat
- Continue until all cards are drawn.
- Each player should end up with **13 cards**.

---

### Output

Each time a player draws a card, print:
Player {X} drew a {card}

---

After all cards are dealt, print each player’s hand.

👉 Each card must include **both rank and suit**, for example:

- `2 of Hearts`
- `10 of Spades`
- `K of Clubs`
- `A of Diamonds`

Print format:

Player 1 hand: [2 of Hearts, 10 of Spades, K of Clubs, ...]
Player 2 hand: [...]
Player 3 hand: [...]
Player 4 hand: [...]

---

## 🧠 Part 2: Trick-Taking Game

### Objective

Simulate a full trick-taking game using the cards dealt in Part 1.

---

### Rules

#### 1. Starting Player

- One Player starts the first trick.

#### 2. Playing Cards

- The starting player plays **any card** from their hand.
- This determines the **starting suit** for the trick.

#### 3. Following Players

- Each of the other players must:
  - Play a card of the **same suit** as the starting suit if they have one.
  - Otherwise, they may play **any card**.
  - You can choose any valid card in this step. Do not worry about player strategy.

#### 4. Output Each Move

For each card played, print:

Player {X} played {Card}

---

#### 5. Determining the Winner

- The winner of the trick is the player who:
  - Played the **highest rank card**
  - Among cards that match the **starting suit**

Print:

Player {X} wins the trick

---

#### 6. Next Trick

- The winner becomes the **starting player** for the next trick.

---

#### 7. Game End

- The game ends after all players have played all their cards.
- There should be **13 tricks total**.

---

### Notes

- You must enforce the **follow-suit rule** correctly.
- You may choose any valid card when multiple options exist.
- No advanced strategy is required.

---

## 🧮 Part 3: Scoring

### Objective

Extend your game to include a scoring system based on the cards played in each trick.

---

### Scoring Rules

At the end of each trick, the **winning player earns points** based on the cards played in that round:

- `5` → **5 points**
- `10` → **10 points**
- `K` → **10 points**
- All other cards → **0 points**

---

### Requirements

#### 1. Trick Result Output

For each trick, print:

Player {X} wins the trick ({Y} points)

Where:

- `{X}` = winner of the trick
- `{Y}` = total points from all cards played in that trick

---

#### 2. Final Scores

After all 13 tricks are completed, print each player’s total score:

Player 1: {X} points
Player 2: {Y} points
Player 3: {Z} points
Player 4: {W} points

---

#### 3. Overall Winner

Print the player with the highest score:

Winner: Player {X}

---

### Notes

- You must:
  - Sum points from all cards in each trick
  - Accumulate scores across all rounds
- If there is a tie:
  - You may return multiple winners OR
  - Choose any consistent tie-breaking rule

---

### 💡 Example (Single Trick)

Cards played:

Player 1: 5 of Hearts
Player 2: 10 of Hearts
Player 3: 2 of Hearts
Player 4: K of Spades

Total points = **25**

Output:

Player 2 wins the trick (25 points)

# 👥 Friend Recommender System

## 📖 Overview

You are given a partially implemented social network system that supports users and friendships. However, the system contains **bugs and incomplete functionality**.

Your goal is to:

1. Understand the existing code
2. Fix bugs in the social network logic
3. Implement a friend recommendation system
4. Optimize your solution for performance
