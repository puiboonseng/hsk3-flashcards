# HSK 3 Lesson 15 flashcards

Self-contained adaptive flashcards for **HSK Standard Course 3, Lesson 15** (其他都没什么问题), the lesson from the 6 November 2026 class.

Open `index.html` in a browser, or use the deployed site. No build step.

## How a review works

- The front shows Chinese only.
- Flip the card for tone-marked pinyin, the meaning, and a short note. The Chinese stays on the card.
- **Perfect (word + tone)** raises that card’s strength by 1, up to 5.
- **Word, wrong tone** means the word was right and the tone was not. A new card moves to strength 1. A card already at 4 or 5 drops to 3, so it leaves Mastered and stays in practice. Strength in between stays put.
- **Didn’t remember** lowers strength by 2, down to 0.
- Weaker cards are drawn more often. Strength is stored in this browser’s `localStorage`.
- Mastered means strength 5. Learning is 1–4. New is 0.

Keyboard: Space or Enter flips. `1` is Perfect. `2` is Word, wrong tone. `3` is Didn’t remember.

## Deck

Words, grammar, and textbook phrases from Lesson 15:

- 除了……以外 with 都 (except) or 还/也 (besides)
- Question words with 都/也 meaning “any”
- Adjective + 极了

The later review class (around 26 November) was not stored in this repository, so those extra notes are not in the deck.
