# College Generator Quiz

A Java desktop application built with Apache Maven that generates interactive quizzes tailored to different college programs and difficulty levels. It includes a graphical user interface (GUI), a built-in question bank, and a score tracking system.

## Features
- **Program & Difficulty Selection:** Supports categorized quizzes based on college `Program` and difficulty `Level`.
- **Built-in Question Bank:** Pre-loaded quiz questions managed by `QuestionBank`.
- **Score Tracking:** Saves and manages user quiz results via `ScoreManager` and `ScoreRecord`.
- **Desktop Interface:** Interactive GUI powered by `QuizFrame`.

## Project Structure
```text
CollegeGeneratorQuiz/
├── pom.xml
└── src/
    └── main/
        └── java/
            ├── com/mycompany/collegegeneratorquiz/
            │   └── Main.java             # Application entry point
            └── com/quizgen/
                ├── data/
                │   ├── QuestionBank.java # Quiz questions repository
                │   └── ScoreManager.java # Score tracking and management
                ├── model/
                │   ├── Level.java        # Difficulty level model
                │   ├── Program.java      # College program model
                │   ├── Question.java     # Question entity model
                │   └── ScoreRecord.java  # User score record model
                └── ui/
                    └── QuizFrame.java    # Main GUI window
