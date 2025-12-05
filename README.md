✂️ Rock–Paper–Scissors Game (Python)

A simple and interactive Rock–Paper–Scissors game built in Python, where a player competes against the computer. The game keeps track of scores, determines winners for each round, and displays the final results when the player ends the match.

rockpaperscissor

⭐ Features

🎮 Player vs Computer gameplay

🎯 Randomized computer choices

🧠 Game logic for win/lose/tie scenarios

🔢 Score tracking for both player and CPU

🔚 Option to end the game with the command "End"

📊 Displays final scores and match result

🧠 How the Game Works

The computer randomly selects Rock, Paper, or Scissor.

The player enters their choice.

The program checks:

If both choices match → Tie

If player beats computer → Player wins

Otherwise → CPU wins

Scores are updated after every round.

When the player types "End", the game:

Stops the loop

Prints final CPU & player scores

Declares the overall winner

📁 Code Structure
Variables

choices → List of possible game choices

computer → Computer’s selection

cpu_score, player_score → Score counters

Game Loop

A while True loop that continuously:

Takes player input

Compares with computer’s choice

Prints round result

Updates scores

Breaks when the player enters "End"

▶️ How to Run
python rockpaperscissor.py

📦 File Included

rockpaperscissor.py — Main game script
