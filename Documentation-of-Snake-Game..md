Welcome to the Snake-game wiki! This wiki documents the development process, game concept, features, testing, and progress evaluation.

-Game Title: Snake Game.
-Storyline: This is a classic snake game where the user uses arrow keys to control the snake. The snake has limited space to move around, any sort of collision causes the round to end, food is scattered around the field , once eaten the timer resets and the snake grows larger.

-Features: 
- 2D gameplay in a single level
- Snake controlled by arrow keys
- Energy level decreases over time
- Food items to collect and grow and appears at random positions
- Game over occurs if:
  - Snake collides with itself
  - Snake hits the wall
  - Energy reaches zero 

-Initial Design:
- Single level with one rectangular playing field
- Snake is represented by segments on screen and starts in the centre
- Food appears randomly on the grid as soon as it's eaten

-Testing:
-Testing done manually with different scenarios.

-Progress Evaluation:
-Currently implemented basic gameplay, working on adding energy mechanics and UI.

Under Testing of Features:
Test Case                | Expected Result                | Actual Result   | If it passed or failed
Snake collides with wall | Game ends with "Game Over" msg | Game over shown | Pass

-Written Evaluation of Progress
-At the current stage:
- Snake movement implemented.
- Food spawning implemented.
- Collision detection works for walls and self.
- Next steps: Add energy mechanic, improve UI, and increase game polish.

Development Details And Commit History:

Commit Message                   | Description                                                   | Date (month of August)
Initial commit: Project setup    | Created project folder and initialized Git repository         | 6th August
Add basic Pygame window          | Set up game window with fixed size and title                  | 6th
Implement snake movement         | Added snake segments, movement logic, and arrow key controls  | 6th
Add food spawning and eating     |Food appears randomly; snake grows when food is eaten          | 7th
Implement snake movement         | Added snake segments, movement logic, and arrow key controls  | 7th
Add food spawning and eating     |Food appears randomly; snake grows when food is eaten          | 8th
Implement collision detection    | Detect collision with walls and snake itself; game over       | 8th
Add scoring system               | Score increments each time food is eaten                      | 8th
Implement energy mechanic        |Energy decreases over time; eating food replenishes energy     | 9th
Update README/wiki documentation | Document game concept, features, and development stages       | 9th
Implement collision detection    | Detect collision with walls and snake itself; game over       | 10th
Add scoring system               | Score increments each time food is eaten                      | 11th
Implement energy mechanic        |Energy decreases over time; eating food replenishes energy     | 11th
Update README/wiki documentation | Document game concept, features, and development stages       | 11th





