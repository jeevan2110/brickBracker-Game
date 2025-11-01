# 🧱 Brick Breaker Game (Java Project)

## 📘 Overview
This is a classic **Brick Breaker (Breakout Ball)** game built completely in **Java** using **Swing and AWT** for the GUI (Graphical User Interface).  
The player controls a paddle at the bottom of the screen to bounce a ball that breaks bricks arranged at the top.  
The goal is to break all the bricks without letting the ball fall below the paddle.

---

## ⚙️ Technologies Used
- **Java (Core Java)**
- **Swing** (for GUI elements like JFrame, JPanel, Timer)
- **AWT** (for graphics and event handling — keyboard and collision detection)

---

## 🎮 How It Works
1. The **Main.java** file creates a window (`JFrame`) and starts the game by calling the `Gameplay` class.
2. The **Gameplay.java** file handles:
   - Drawing all elements (ball, paddle, bricks, score).
   - Detecting key presses (Left, Right, Enter).
   - Controlling ball movement and collision with walls, paddle, and bricks.
   - Updating score and restarting the game.
3. The **MapGenerator.java** file generates the grid of bricks and draws them dynamically.
   - When a brick is hit by the ball, it disappears and increases the score.

---

## 🎯 Game Rules
- Use **Right Arrow (→)** and **Left Arrow (←)** keys to move the paddle.
- Break all bricks to **win** the game.
- If the ball touches the bottom, **Game Over**.
- Press **Enter** to restart the game after winning or losing.

---

## 🧩 Project Structure
```
brickBracker/
│
├── Main.java          → Launches the game window.
├── Gameplay.java      → Contains game logic, drawing, and user interaction.
└── MapGenerator.java  → Handles the creation and drawing of bricks.
```

---

## 🖥️ How to Run the Game
1. Open the project in **Eclipse** or any Java IDE.
2. Make sure all files are inside the **`brickBracker`** package.
3. Run the `Main.java` file.
4. The game window will appear — start playing with arrow keys!

---

## 💡 Interview Explanation (Simple)
> “This is a small interactive **Java desktop game** I built using **Swing and AWT**.  
It uses **event-driven programming** — key events control the paddle, and a timer updates the ball movement.  
I used **object-oriented concepts** like classes and encapsulation to separate the logic for the game (`Gameplay`), the window (`Main`), and the brick generation (`MapGenerator`).  
It helped me understand how GUI rendering, collision detection, and animation timing work in Java.”

---

## 🏆 Key Concepts Learned
- Java Swing GUI programming
- Event handling (KeyListener, ActionListener)
- Collision detection using rectangles
- Object-oriented design in game logic
- Timer-based animation in Java
