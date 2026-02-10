# Simple Quiz Application

A responsive and interactive quiz application built with HTML, CSS, and JavaScript that allows users to test their knowledge on various topics.

## 🎯 Features

- **Interactive Quiz Interface**: Clean and user-friendly design
- **Multiple Choice Questions**: 5 diverse questions covering different topics
- **Visual Feedback**: Immediate color-coded feedback for correct/incorrect answers
- **Score Tracking**: Keeps track of user's performance throughout the quiz
- **Responsive Design**: Works well on different screen sizes
- **Restart Functionality**: Play again option at the end

## 📁 File Structure

```
Quiz/
├── index.html      # Main HTML structure
├── style.css       # Styling and visual design
├── script.js       # Quiz logic and functionality
└── README.md       # This documentation file
```

## 🚀 How to Run

1. **Download/Clone** the project files to your local machine
2. **Open** `index.html` in any modern web browser
3. **Start playing** - the quiz will begin automatically

_No internet connection or server required - it runs directly in the browser!_

## 🎮 How It Works

### Quiz Flow

1. **Start**: The quiz begins automatically with the first question
2. **Answer Selection**: Click on any answer option
3. **Immediate Feedback**:
   - ✅ Correct answers turn **green** (#9aeabc)
   - ❌ Incorrect answers turn **red** (#ff9393)
   - The correct answer is also highlighted when revealed
4. **Navigation**: Click "Next" to proceed to the next question
5. **Results**: After all 5 questions, see your final score
6. **Replay**: Click "Play Again" to restart the quiz

### Question Topics

The quiz includes 5 questions on:

- Geography (capitals)
- Astronomy (planets)
- Biology (animals)
- Literature (authors)
- Geography (countries)

## 🔧 Technical Implementation

### HTML Structure

- **Container**: `.app` div contains the entire quiz interface
- **Header**: Simple "Simple Quiz" title
- **Question Display**: `#question` element shows current question
- **Answer Buttons**: Dynamically generated buttons in `#answer-buttons` container
- **Navigation**: `#next-btn` for progression

### JavaScript Logic

```javascript
// Core variables
const questions = [...];           // Array of question objects
let currentQuestionIndex = 0;      // Track current question
let score = 0;                     // Track user score

// Main functions
startQuiz()          // Initialize/restart the quiz
showQuestion()       // Display current question and answers
selectAnswer()       // Handle answer selection and feedback
showScore()          // Display final results
handleNextButton()   // Navigate between questions
```

### CSS Styling

- **Color Scheme**: Blue background (#0f5e86) with white content area
- **Typography**: Poppins font for modern, clean appearance
- **Responsive Design**: Flexible container with max-width constraints
- **Interactive Elements**: Smooth transitions and hover effects
- **Visual Feedback**: Distinct colors for correct/incorrect answers

### Key Features Implementation

#### 1. Dynamic Question Generation

```javascript
currentQuestion.answers.forEach((answer) => {
  const button = document.createElement("button");
  button.innerHTML = answer.text;
  button.classList.add("btn");
  button.dataset.correct = answer.correct;
  button.addEventListener("click", selectAnswer);
  answerButtonsElement.appendChild(button);
});
```

#### 2. Answer Validation & Feedback

```javascript
function selectAnswer(e) {
  const selectedBtn = e.target;
  const isCorrect = selectedBtn.dataset.correct === "true";

  if (isCorrect) {
    selectedBtn.classList.add("correct");
    score++;
  } else {
    selectedBtn.classList.add("incorrect");
  }
  // Disable all buttons and show correct answer
}
```

#### 3. State Management

- **resetState()**: Clears previous answers and hides next button
- **score tracking**: Incremented only for correct answers
- **question navigation**: Sequential progression through question array

## 🎨 Customization

### Adding New Questions

Modify the `questions` array in `script.js`:

```javascript
{
  question: "Your question here?",
  answers: [
    { text: "Answer 1", correct: false },
    { text: "Answer 2", correct: true },
    { text: "Answer 3", correct: false },
    { text: "Answer 4", correct: false }
  ]
}
```

### Styling Modifications

- **Colors**: Change color values in `style.css`
- **Fonts**: Modify `font-family` in the global `*` selector
- **Spacing**: Adjust `padding` and `margin` values
- **Sizes**: Modify `font-size` and `width` properties

### Adding Features

- Timer functionality
- Category selection
- Difficulty levels
- Sound effects
- Animation effects

## 📱 Browser Compatibility

Works on all modern browsers:

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 🛠️ Development Notes

### Best Practices Implemented

- **Separation of Concerns**: HTML, CSS, and JavaScript in separate files
- **Event Delegation**: Efficient event handling for dynamic elements
- **DOM Manipulation**: Clean and efficient element creation/updates
- **State Management**: Clear tracking of quiz progress
- **Responsive Design**: Mobile-friendly layout

### Potential Improvements

- Local storage for high scores
- Question randomization
- Progress indicator
- Hint system
- Multiple quiz categories

## 🤝 Contributing

Feel free to:

- Add more questions to the quiz
- Improve the styling and design
- Add new features and functionality
- Fix any bugs or issues
- Optimize performance

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

**Enjoy the quiz!** 🎉
