# AI Automated Home Service Robot Simulation

An intelligent simulation of a home service robot demonstrating various core concepts of Artificial Intelligence, including pathfinding algorithms, constraint satisfaction problems (CSP), knowledge-based reasoning, and hierarchical planning. It features both a Command-Line Interface (CLI) and a fully interactive Graphical User Interface (GUI) built with Tkinter.

## 🌟 Features

- **Live Simulation Map**: Visualizes the robot's environment, obstacles, and key locations (Kitchen, Living Room, Bedroom, Charger) in real-time.
- **Pathfinding Algorithms**: Compare different search algorithms to navigate the house, including:
  - A* Search (A-Star)
  - Breadth-First Search (BFS)
  - Depth-First Search (DFS)
  - Uniform Cost Search (UCS)
  - Greedy Best-First Search
- **Intelligent Task Scheduling**: Uses a Constraint Satisfaction Problem (CSP) solver to organize tasks efficiently (e.g., ensuring charging before serving tea).
- **Knowledge-Based Reasoning**: Implements a simple expert system using forward chaining (e.g., deducting that the robot should charge when the battery is low).
- **Hierarchical Planning**: Breaks down complex tasks like "Serve Tea" into executable subtasks (`navigate`, `pick`, `drop`).
- **Interactive GUI**: A modern, dark-themed Tkinter GUI allowing users to manually command the robot, toggle AI scheduling, and observe real-time system logs.

## 🛠️ Technology Stack

- **Language:** Python 3.x
- **GUI Framework:** Tkinter, ttk (built-in Python)
- **Core AI Concepts:** 
  - Search Algorithms (Heuristic and Uninformed)
  - CSP (Constraint Satisfaction Problem) with backtracking search
  - Forward Chaining Inference Engine

## Screenshots
 <img src="screenshots/1.png">  
 <img src="screenshots/2.png">  
 <img src="screenshots/3.png">  
 <img src="screenshots/4.png">  
 <img src="screenshots/5.png">  

## 📁 Project Structure

- `gui.py` - The main entry point for the Graphical User Interface application.
- `main.py` - The entry point for the Command-Line purely text-based logic demo.
- `robot.py` - Defines the Robot class (state, battery, movement).
- `environment.py` - Manages the grid world, obstacles, and predefined locations.
- `search.py` - Implements the various pathfinding search algorithms (A*, BFS, DFS, etc.).
- `csp.py` - Solves scheduling constraints using CSP and backtracking search.
- `knowledge_base.py` - A basic forward-chaining rule engine for the robot's logic.
- `planner.py` - Handles breaking down high-level goals into step-by-step actions.

## 🚀 How to Run

### Prerequisite

Make sure you have Python installed on your system. This project relies entirely on Python's standard libraries, meaning **no additional dependencies** are required (e.g., no `pip install` needed).

### Running the Graphical User Interface (GUI)

The GUI is the recommended way to interact with the project:

```bash
python gui.py
```

### Running the Command-Line Demo

If you want to view a text-only demonstration of the AI logic (CSP, reasoning, pathfinding) executing sequentially in the terminal:

```bash
python main.py
```

## 🎮 How to Use the GUI

1. **Map Interaction**: You can click on empty grid cells on the simulation map to dynamically place new obstacles (walls).
2. **Manual Controls**: Select a "Pickup" location and "Deliver" location, pick your preferred pathfinding algorithm, and hit "EXECUTE SINGLE TASK".
3. **Intelligent Scheduling**: Check off multiple tasks (Clean House, Serve Tea, Recharge Battery) and click "PRIORITIZE & EXECUTE". The CSP solver will determine the optimal schedule and the robot will automatically execute them sequentially.
4. **Maintenance**: Use the "CHARGE" button to command the robot to head back to its charging station, or "RESET" to snap everything back to default.
