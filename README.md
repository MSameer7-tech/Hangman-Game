# 🪓 Hangman Game

A terminal-based Hangman game implemented in Python. Test your vocabulary and try to guess the hidden word before the man is fully hanged!

## 🚀 Features

- **Large Word Bank**: Uses a comprehensive list of words from `hangman_words.py`.
- **ASCII Art Visuals**: Dynamic hangman stages and game logo using ASCII art.
- **Interactive Gameplay**: Real-time feedback on correct and incorrect guesses.
- **Duplicate Guess Protection**: Warns you if you've already guessed a letter.
- **Lives System**: Start with 6 lives, losing one for every incorrect guess.

## 🎮 How to Play

1.  **Run the game** (see below).
2.  The game will choose a random word and display it as underscores.
3.  Type a letter and press `Enter` to make a guess.
4.  If the letter is in the word, it will be revealed.
5.  If the letter is NOT in the word, you lose a life, and a part of the hangman is drawn.
6.  Win by guessing all letters in the word. Lose if you run out of lives (6 attempts).

## 🛠️ Requirements

- **Python 3.x**
- No external libraries required (uses built-in `random` module).

## 🏃 How to Run

1. **Clone the repository:**
   ```bash
   git clone https://github.com/MSameer7-tech/Hangman-Game.git
   cd Hangman-Game
   ```

2. **Run the game:**
   ```bash
   python main.py
   ```

## 📂 Project Structure

- `main.py`: The core game logic and user interaction.
- `hangman_art.py`: Contains the game logo and the ASCII art for the hangman stages.
- `hangman_words.py`: A module containing a list of potential words for the game.
