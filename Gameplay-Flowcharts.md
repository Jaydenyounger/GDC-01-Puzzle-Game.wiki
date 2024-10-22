### Puzzle Flowchart
![Jigsaw Puzzle Gameplay loop](https://github.com/user-attachments/assets/c23b973c-dcb3-493e-85ee-c4666eb085a5)

The jigsaw puzzle operates on a straightforward loop mechanic, where the players meticulously manipulate and reposition each puzzle piece to assemble a cohesive image.

Puzzle Flowchart:

       The player starts the game: The player starts the level and is given a Jigsaw puzzle to solve.

       The player picks a puzzle piece: The player picks an open puzzle piece.

       What direction?: Move the puzzle piece up, down, left, and right.

       Is the puzzle solved?: If the player solves the puzzle, complete the game, and if the player does not complete the puzzle, select a new piece.

### Feedback Flowchart
![Jigsaw Game feedback loop drawio](https://github.com/user-attachments/assets/0386a639-7921-4a47-8db0-97421db955ec)

       Player starts up the game: Play a starting sound queue to notify the player that they have started the level.

       The player picks a puzzle piece: The player hears a click sound effect as feedback and sees a glow visual effect when an object is selected.

       Player moves puzzle piece: Player an object sliding to give movement feedback to the player.

       You completed the puzzle: Play a sound effect and display the results on a UI.

### Obstacle Flowchart
![Jigsaw Puzzle Obstical loop drawio](https://github.com/user-attachments/assets/02a3f19c-be91-4656-ba73-4e5c1351baf8)

       In order to place a puzzle piece, there needs to be an open space on the board. The presence of other puzzle pieces or the board itself can prevent the player from being able to place a puzzle piece into a particular spot.
