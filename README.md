# Python Quiz Game

A beginner-friendly command-line quiz game built with Python. Answer ten multiple-choice questions, receive instant feedback, and see your final score.

## Features

- 10 multiple-choice questions about general knowledge and Python basics.
- Randomized question order for each round.
- Randomized answer-option order.
- Input validation for answer selections.
- Immediate feedback showing whether each answer is correct.
- Automatic score and percentage calculation.
- Performance message based on the final score.
- Option to play another round.

## Technologies Used

- Python 3
- `random` module from the Python standard library
- Lists and dictionaries
- Functions, loops, and conditional statements
- User input and formatted output

## Requirements

- Python 3 installed.
- No third-party packages are required.

## How to Run

1. Clone or download this repository.
2. Open a terminal in the project directory.
3. Run:

```bash
python quiz_game.py
```

On some systems, use `python3 quiz_game.py`.

## How to Play

1. The game displays ten questions in a randomized order.
2. Each question has four numbered options.
3. Enter a number from 1 to 4 to select your answer.
4. The game tells you whether your answer is correct and displays the correct answer when it is not.
5. At the end, view your score and percentage.
6. Enter `y` to play another round, or another response to exit.

## Project Structure

```text
quiz-game/
├── README.md
├── quiz_game.py
└── .gitignore
```

## Customization

You can add or edit questions in the `questions` list inside `quiz_game.py`. Each question contains the question text, four answer options, and the correct answer.

## Future Improvements

- Add difficulty levels.
- Allow users to choose quiz categories.
- Save high scores between sessions.
- Load questions from a separate JSON file.

## License

No license has been specified for this project.
