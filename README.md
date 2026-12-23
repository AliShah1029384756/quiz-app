# Quiz App

A timed, browser-based general-knowledge quiz built with HTML, CSS and vanilla JavaScript. Players answer a shuffled set of ten multiple-choice questions, receive immediate answer feedback, earn time-based points and see a final performance summary.

**Project type:** Frontend web application  
**Domain:** Education / quiz and knowledge practice  
**Repository:** [AliShah1029384756/quiz-app](https://github.com/AliShah1029384756/quiz-app)  
**Live preview:** [Open Quiz App](https://htmlpreview.github.io/?https://github.com/AliShah1029384756/quiz-app/blob/main/index.html)

---

## 1. Overview

Quiz App is a single-page timed quiz experience. It contains a start screen, an active quiz screen and a results screen. The question set is defined directly in JavaScript; each run shuffles the question order and tracks the player's score and correct answers.

The application runs entirely in the browser. It does not use a backend, account system or remote question service.

## 2. Implemented Features

Verified in `index.html`, `app.js` and `style.css`:

- Ten built-in general-knowledge multiple-choice questions.
- Four answer options per question.
- Randomized question order at the start of each run.
- A 15-second countdown for each question.
- Urgent timer styling when five seconds or less remain.
- Automatic timeout handling; an unanswered question is counted as wrong.
- Immediate correct-answer feedback and selected-wrong-answer feedback.
- Correct option is revealed after an incorrect answer or timeout.
- Answer options are disabled after a response.
- Ten-point base score plus remaining time for a correct answer.
- Running score and question counter.
- Progress bar updated as questions advance.
- Short delay before moving to the next question.
- Final score, correct count and wrong count.
- Result message changes according to percentage of correct answers.
- Play Again button to restart with a newly shuffled question order.
- Animated screen entrance and pulsing urgent timer.

## 3. Technology and Tools

| Area | Technology | Evidence / role |
|---|---|---|
| Structure | HTML5 | `index.html` defines start, quiz and result screens. |
| Styling | CSS3 | `style.css` and embedded page-level styles define layout, feedback and animation. |
| Application logic | Vanilla JavaScript | `app.js` manages question data, timers, scoring and screen state. |
| Browser APIs | DOM APIs, event listeners, `setInterval`, `setTimeout`, `clearInterval` | Question rendering, countdown, transitions and timer cleanup. |
| Typography | Google Fonts (Syne, Inter) | Linked from Google Fonts in `index.html`. |
| Preview | HTML Preview URL | README link; does not establish a dedicated production deployment. |

**Not present in the inspected repository:** a framework, backend, database, authentication, persistent score history, external question API, package manifest, build system, automated test suite or CI/CD configuration. No specific IDE/editor is identified.

## 4. Quiz Rules and Scoring

- Every quiz run contains all ten questions, in randomized order.
- Each question has a 15-second countdown.
- Selecting an option ends the timer for that question.
- If the timer reaches zero, the question is recorded as unanswered/incorrect.
- A correct answer earns:

  `10 + remaining seconds`

  The remaining time cannot add a negative bonus.
- An incorrect or timed-out answer earns zero points.
- The correct option is shown, then the next question loads after approximately 1.2 seconds.
- Final wrong count is calculated as total questions minus correct answers.

Result bands in the implementation:

| Correct-answer percentage | Result |
|---:|---|
| 100% | Perfect Score |
| 70% to below 100% | Great Job |
| 40% to below 70% | Not bad |
| Below 40% | Keep Learning |

## 5. Architecture and State Flow

The question bank is a static JavaScript array. At quiz start, the application creates a shuffled copy and resets the current question index, score and correct-answer count.

Main state variables:

- `shuffled`: question order for the current run.
- `currentIndex`: active question position.
- `score`: accumulated points.
- `correctCount`: number of correct answers.
- `timerInterval`: active countdown interval identifier.
- `timeLeft`: remaining seconds for the current question.

Application flow:

1. Player selects Start Quiz.
2. Questions are shuffled and state is reset.
3. The active question and four options are rendered.
4. A 15-second timer starts.
5. A selected answer or timeout reveals the correct answer and updates scoring.
6. The next question loads after the feedback delay.
7. After the tenth question, the result screen calculates and displays performance.
8. Play Again resets the quiz and starts a new shuffled run.

## 6. Repository Structure

```text
quiz-app/
├── index.html   # Page structure, screens and embedded page styles
├── style.css    # Quiz cards, options, feedback, progress and animations
├── app.js       # Question bank, timer, scoring and quiz flow
└── README.md    # Project documentation
```

## 7. Run Locally

No package installation or build step is required.

1. Clone or download the repository.
2. Open `index.html` in a modern browser.
3. Select Start Quiz.
4. Answer each question before its countdown expires.
5. Review the final result and select Play Again to restart.

JavaScript must be enabled. The quiz does not require local storage or an internet connection for its core question flow; Google Fonts require network access to load the selected fonts.

## 8. Quality Observations and Limitations

The following are static source-review findings, not claims of runtime reproduction:

- **Question set is fixed:** the same ten questions are used on every run; only their order is shuffled.
- **No question categories or difficulty selection:** all questions belong to one general-knowledge set.
- **No score persistence:** results are not saved after the session; there is no leaderboard or history.
- **No question API or authoring interface:** questions and correct answers must be edited in the source.
- **Shuffle algorithm:** questions are shuffled using `array.sort(() => Math.random() - 0.5)`, which is not a statistically uniform shuffle. Fisher–Yates would be preferable.
- **Answer interaction:** options are clickable list items rather than native buttons. Keyboard navigation, semantic control behavior and screen-reader accessibility need improvement.
- **Timer and transition lifecycle:** interval cleanup is present when a new timer starts and when an answer is selected. The delayed question transition uses `setTimeout` without retaining a timeout handle; repeated interactions or leaving the page during the delay are not explicitly managed.
- **No pause/reduced-motion setting:** the timer cannot be paused and animation preferences are not explicitly respected.
- **Responsive behavior:** the hero and statistics adapt at a 900px breakpoint, but narrow-device behavior and touch usability have not been runtime tested.
- **No automated tests:** question progression, timeout, scoring boundaries and restart behavior are not covered by a test suite.

This is a small learning/demo quiz, not a validated assessment platform or standardized examination system.

## 9. Verification Status

**Review performed:** Static inspection of `index.html`, `app.js` and `style.css`.

No browser-based functional, accessibility, mobile or cross-browser test run is claimed.

Recommended manual checks:

- Complete a quiz with all correct answers and verify the maximum score.
- Test wrong answers and timeout behavior.
- Verify the score formula at different remaining times.
- Check all result-message percentage boundaries.
- Restart several times and confirm state resets and question order changes.
- Test rapid clicks, keyboard navigation, screen readers and reduced-motion settings.
- Test narrow mobile screens and browser resizing.

## 10. Learning Outcomes

This project demonstrates practice with:

- Modeling a static question bank as JavaScript objects.
- Managing multi-screen application state.
- Timed interactions and interval cleanup.
- Event-driven answer selection.
- Scoring rules and conditional result messages.
- Randomized question ordering.
- Dynamic DOM rendering and progress indicators.
- CSS transitions and animation states.

## 11. Potential Improvements

Recommendations, not current features:

1. Replace the random sort comparator with Fisher–Yates shuffling.
2. Use semantic buttons for answer options and add keyboard support.
3. Store and cancel pending transition timeouts safely.
4. Add question categories, difficulty levels and configurable quiz length.
5. Add a question authoring/data file and optional external question source.
6. Add persistent score history or a leaderboard only with a clear storage/privacy design.
7. Add accessibility, reduced-motion and mobile usability improvements.
8. Add automated tests for scoring, timeouts, result thresholds and restart.

## 12. Ownership and Credits

The repository is maintained under the GitHub account `AliShah1029384756`. The inspected repository does not identify third-party code credits or include a license file. Do not assume unrestricted reuse permissions without a confirmed license.

---

*Documentation reflects the source files inspected at the time of update. Re-check implementation details when the application changes.*
