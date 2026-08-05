# Game Glitch Investigator: Applied AI System

## Base Project
This project is an extension of my Module 1 submission: Game Glitch Investigator. The original project was a deliberately broken number-guessing game built with Streamlit, where my task was to find and fix three bugs: a state bug causing the secret number to reset, reversed hint logic, and a flawed scoring formula. The original system had basic pytest coverage added after the fixes.

## Title and Summary
Game Glitch Investigator is a Streamlit-based number guessing game extended with a reliability testing system. The player guesses a secret number within a limited number of attempts across three difficulty levels, receiving hints and a score after each guess. This version adds structured automated testing, a conftest.py fix for reproducible test runs, and a system architecture diagram documenting how data flows through the app.

## Architecture Overview
The system has four main components: the Streamlit UI (app.py), the game logic functions (logic_utils.py), the pytest test suite (tests/), and the architecture diagram (diagrams/architecture.mmd). A user guess flows from the UI into parse_guess() for validation, then check_guess() to compare against the secret, then update_score() to adjust the score. The test suite verifies all three logic functions independently of the UI.

## Setup Instructions
1. Clone the repo: git clone https://github.com/jiyun4/applied-ai-system-project.git
2. Enter the folder: cd applied-ai-system-project
3. Install dependencies: pip install -r requirements.txt
4. Run the app: python -m streamlit run app.py
5. Run tests: pytest

## Sample Interactions

Example 1 - correct guess after several attempts:
User guesses: 54 → Go Higher
User guesses: 78 → Go Higher
User guesses: 86 → Go Lower
User guesses: 79 → Correct! Final score: 50

Example 2 - first guess win (Easy mode):
User guesses: 11 → Correct! Final score: 100

Example 3 - invalid input handling:
User guesses: abc → That is not a number.
User guesses: 3.7 → parsed as 3, game continues normally

## Design Decisions
The game logic was kept entirely separate from the UI in logic_utils.py so that each function can be tested independently without running Streamlit. The scoring formula rewards speed - a first-attempt win earns 100 points and each subsequent attempt deducts 10, with a floor of 10 points so the player always earns something for winning. Wrong guesses deduct 5 points symmetrically regardless of direction, which keeps the scoring simple and fair.

## Testing Summary
6 out of 6 automated tests pass. All core logic functions (parse_guess, check_guess, update_score) are covered. The system also logs every guess and score update to game.log so failures can be traced without re-running the app.

| Test Input | Evaluation Criteria | Result |
|---|---|---|
| Valid integer 54 | Parsed correctly as int | Pass |
| Float input 3.7 | Parsed as 3, no crash | Pass |
| Non-numeric abc | Returns error message | Pass |
| Correct guess | Returns Win outcome | Pass |
| First attempt win | Score = 100 | Pass |
| Wrong guess | Score decreases by 5 | Pass |

## Reproducible Execution Evidence

Running the tests:
$ pytest
collected 6 items
tests/test_game_logic.py ...     [ 50%]
tests/test_score_glitches.py ... [100%]
6 passed in 0.01s

AI Feature - Reliability System catching a real bug:
Before the fix, the original scoring formula had an off-by-one error.
Running the test suite against the broken code produced this failure:
FAILED tests/test_score_glitches.py::test_score_win_first_attempt
AssertionError: assert 80 == 100
After correcting the formula from 100 - 10 * (attempt_number + 1)
to 100 - 10 * (attempt_number - 1), all tests passed:
6 passed in 0.01s

Guardrail - invalid input handling:
Input: abc → parse_guess returns None → app displays That is not a number.
Input: 3.7 → parse_guess returns 3 → game continues normally

## Reflection
This project taught me that bugs in AI-generated code are often subtle - the logic looks plausible at first glance but breaks under specific conditions. Writing tests before trusting the output is the most reliable way to catch these issues. Extending the project also showed me how separating logic from UI makes a system much easier to test and maintain.

## Portfolio Reflection
This project shows that I can take broken AI-generated code, systematically identify what went wrong, fix it, and build a test suite that prevents the same bugs from returning. Responsible AI engineering is not just about getting code to run - it is about making sure it runs correctly, consistently, and in a way that others can verify. I approach AI tools as collaborators to critique and improve, not just sources of code to accept uncritically.
