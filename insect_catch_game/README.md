# 🐞 Insect Catch Game

An interactive and fun browser-based game developed using HTML, CSS, and JavaScript. Players can choose their favourite insect, catch randomly appearing insects, and increase their score while enjoying an engaging gaming experience.


## 🎥 Demo Video

[▶️ Watch Project Demonstration](ADD_YOUR_VIDEO_LINK_HERE)

---

## 📌 Project Overview

The **Insect Catch Game** is a simple interactive game where players select an insect and try to catch as many insects as possible.

After selecting an insect, the game screen appears and insects start showing up at random locations. Players can click on the insects to catch them and earn points.

As the player catches more insects, additional insects appear on the screen, making the gameplay more challenging and entertaining.

The game also includes a timer and score counter to track the player's progress.

## 🎯 Project Objectives

- To develop an interactive browser-based game.
- To understand JavaScript event handling and DOM manipulation.
- To implement dynamic element creation using JavaScript.
- To practice CSS animations and transitions.
- To improve programming and problem-solving skills.
- To create an engaging and user-friendly gaming experience.

## 🕹️ How to Play

1. Open the game using the Live Demo link.
2. Click the **Start Game** button.
3. Choose your favourite insect from the available options.
4. The game screen will appear.
5. Insects will appear randomly across the screen.
6. Click on the insects to catch them and increase your score.
7. Catch more insects to increase your score.
8. Reach 20 catches to trigger the congratulatory message.

## ✨ Key Features

### 1. Insect Selection
Players can select their preferred insect before entering the game.

### 2. Random Insect Generation
Insects appear at random positions on the screen, making the game more interactive.

### 3. Score Tracking
Every successfully caught insect increases the player's score by one point.

### 4. Timer Functionality
A timer tracks the duration of the gameplay in minutes and seconds.

### 5. Dynamic Insect Creation
After catching an insect, two additional insects are generated at different time intervals.

### 6. Catch Animation
When an insect is caught, a CSS transition creates a shrinking animation before it disappears.

### 7. Achievement Message
A congratulatory message appears when the player reaches a score greater than 19.

### 8. Interactive User Interface
The game uses colourful styling, buttons, animations, and interactive elements to provide an enjoyable experience.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Creates the structure of the game. |
| CSS3 | Handles styling, layouts, animations, and transitions. |
| JavaScript | Implements game logic, insect generation, timer, and score tracking. |

## ⚙️ Working Process

The game works through the combination of HTML, CSS, and JavaScript.

**1. Starting the Game**

When the player clicks the Start Game button, the first screen moves upward to display the insect selection screen.

**2. Selecting an Insect**

The selected insect's image source and alternative text are stored in JavaScript. The game then moves to the main gameplay screen.

**3. Generating Insects**

JavaScript dynamically creates insect elements and assigns them random positions using the `Math.random()` function.

**4. Catching Insects**

An event listener detects when the player clicks an insect. The score increases, and the caught insect receives a CSS class that triggers its shrinking animation.

**5. Adding More Insects**

After catching an insect, the game generates two additional insects using JavaScript timeouts.

**6. Updating the Score and Timer**

The score updates whenever an insect is caught, while the timer updates every second.

**7. Achievement Message**

When the score becomes greater than 19, a congratulatory message becomes visible on the screen.

## 💻 JavaScript Concepts Used

| Concept | Application |
|---|---|
| DOM Manipulation | Creating and updating game elements. |
| Event Listeners | Handling button clicks and insect catching. |
| Functions | Managing game operations. |
| `Math.random()` | Generating random insect positions and rotations. |
| `setTimeout()` | Controlling insect generation and removal timing. |
| `setInterval()` | Updating the game timer. |
| Objects | Storing selected insect information. |
| CSS Class Manipulation | Controlling screen transitions and animations. |

## 🎨 User Interface and Design

The game interface uses:

- Blue background colour.
- White text and buttons.
- Press Start 2P gaming font.
- Interactive insect selection buttons.
- Smooth screen transitions.
- Animated insect-catching effects.

## 🚀 Installation and Setup

Follow these steps to run the project locally.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Bumble-bee6/my-projects.git
```

### Step 2: Navigate to the Project Folder

```bash
cd my-projects/insect_catch_game
```

### Step 3: Open the Project

Open the `index.html` file in your web browser.

The game will be ready to play.

## 📚 Learning Outcomes

Through this project, I gained practical knowledge of:

- HTML, CSS, and JavaScript integration.
- JavaScript DOM manipulation.
- Handling user interactions through event listeners.
- Creating dynamic HTML elements.
- Implementing timers and delayed functions.
- Using CSS transitions and animations.
- Managing scores and game states.
- Developing interactive web applications.

## 🔮 Future Enhancements

Some possible improvements include:

- Adding multiple difficulty levels.
- Introducing a high-score leaderboard.
- Adding background music and sound effects.
- Implementing a pause and restart option.
- Adding a game-over screen.
- Improving mobile responsiveness.
- Introducing more insect varieties and animations.

## 👩‍💻 Author

**Bumble-bee6**

GitHub: [@Bumble-bee6](https://github.com/Bumble-bee6)

## 📂 Project Repository

[View Insect Catch Game Source Code](https://github.com/Bumble-bee6/my-projects/tree/main/insect_catch_game)

---

⭐ If you like this project, consider giving the repository a star!

