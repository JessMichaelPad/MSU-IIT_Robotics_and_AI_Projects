# A* Pathfinding Visualization

**Overview**
An interactive web-based simulation of the A* search algorithm that visualizes how an agent calculates the shortest path around obstacles on a grid.

**Solution Logic**
* **Algorithm:** Implements the A* algorithm using the **Manhattan Distance** heuristic (optimized for non-diagonal movement). It prioritizes paths with the lowest total estimated cost ($f = g + h$).
* **Visualization:** Uses JavaScript `async/await` to create a delay in the search loop, allowing users to watch the algorithm "expand" nodes in real-time.
* **Interaction:** Features a custom drag-and-drop system that uses `document.elementFromPoint` to track the goal and dynamically recalculate heuristic costs.

**Tech Stack**
* Vanilla JavaScript (ES6+)
* Tailwind CSS
* HTML5