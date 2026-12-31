# Quiz Game

A simple multiple-choice quiz app built with Flutter. Pick a category, answer each question before the timer runs out, and try to beat your high score.

## Features

- **Three categories:** Science, Geography and Math, with 3 questions each
- **15-second timer** on every question; running out of time scores no point
- **Instant feedback:** the correct answer turns green, and a wrong pick turns red
- **Shuffled questions** each time you start a category
- **High scores** for each category, kept while the app is running

## Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install) 3.7 or newer
- An emulator, a physical device or a web browser

### Run the app

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
flutter create --project-name quiz_game .   # only needed if the platform folders are missing
flutter pub get
flutter run
```

## Project Structure

All the code is in `lib/main.dart`:

| Part | Purpose |
| --- | --- |
| `Question` | Holds the question text, options and correct answer |
| `categories` | The question bank, grouped by category |
| `highScores` | Best score for each category |
| `HomePage` | Lists the categories and opens the high scores |
| `QuizPage` | Runs the quiz: timer, answers and result |
| `ScoresPage` | Shows the high score for each category |

## Adding Questions

Add entries to the `categories` map. The last number is the position of the correct option, starting at 0:

```dart
'History': [
  Question('In which year did World War II end?',
      ['1943', '1945', '1950'], 1),
],
```

A new category appears on the home and high score screens automatically.

## Possible Improvements

- Save high scores between app restarts, for example with `shared_preferences`
- Shuffle the answer options as well as the questions
- Add more categories and questions
