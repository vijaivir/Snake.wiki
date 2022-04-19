## Introduction
Our previous projects chosen for milestone 1 and 2 did not contain many bugs or opportunities for new feature implementations. After exploring several projects, we chose this Snake game written in Java. We were able to identify bugs and potential new features from inspecting the issue tracker of the original repository, inspecting the code, and executing the game ourselves.

The project is a java-based implementation of the classic snake game with a user controlled snake with the objective of eating food blocks. Every time the snake collides with the food block, the length of the snake increases by one, and the game ends if the snake collides with itself.
 

## Selected Issues (Feature/Bug)
Since this was a relatively small project, we brainstormed ideas on how we could enhance the game and remove bugs. Some of the issues identified were simple to fix but some features such as the two-player mode and pause functionality required a significant amount of time to implement. Below are the features/bugs that were selected and the responsible team member for each implementation:
* Pause Functionality - Karen
* Extra Grey Boxes Bug - Jai
* Main Menu 
	* Implementation - Owen
	* Formatting - Jai
* Two-player Mode - Owen
* Scoreboard and Restart Button - Jai


## Implementation
### Pause Functionality
Overview:
* ESC key added to KeyboardListener
* "paused" boolean added to ThreadsController
* "paused" boolean continuously checked in run function of ThreadsController
* pause function in ThreadsController evokes modal dialog box

This pause functionality is evoked by pressing the ESC key. This was done by adding a case for key 27 (the ESC key) in KeyboardListener class. A "paused" boolean was added in ThreadsController and initialized to the value of false. If the ESC key is pressed, the "paused" boolean will be assigned the value of true. 
The rest of the pause functionality is implemented in the ThreadsController class, specifically in the run and pause functions. As the main logic of this snake game is implemented in the run function, the "paused" boolean's value is checked continuously in the while loop of the run function. If the "paused" boolean has a value of true, the pause function will be called and a modal dialog box (a pop-up) will be created with a button for players to return to the game. When this button is clicked, the "paused" boolean is assigned the value of false and the program continues in the while loop of the run function and game is continued from where it was left off. 
Below is a picture of the pop-up that is displayed when ESC button is pressed:

<img width="689" alt="Screen Shot 2022-04-17 at 10 43 49 PM" src="https://user-images.githubusercontent.com/70666840/163763353-4c3fdc1c-f1bd-4109-95e0-0f29906a38cb.png">

### Extra Grey Boxes (Bug)
When the game was first forked from the original repository, the play space had extra grey boxes displaying on screen that didn't have any functionality as shown in the screenshot below:

![Screen Shot 2022-04-04 at 5 04 56 PM](https://user-images.githubusercontent.com/91633223/163874385-73136c7f-402d-4a3e-a79f-2376269a13c3.png)

When the two-player mode was added, the bug was resolved with the exception of one extra grey box being spawned in the single-player mode. This was due to the call being made to the `ThreadsController.java` class from the `Window.java` [class](https://github.com/realjaidhaliwal/Snake/blob/1526a07bda563bdf7a163a7b8c0c15a5f73506e3/src/main/java/com/snake/game/Window.java#L43). The call for both the single and two-player game modes were passing a tuple representing the starting position of the snake head, but this did not have any function in the single-player mode. Although the bug took some time in finding, it was a simple fix by separating the call from `Window.java` based on the game mode. 

### Added Main Menu
Originally, the game did not have a main menu. When the game was launched, it opened a panel with the game already started. In order to implement the addition of the two-player mode, a menu was needed to select a game mode. This was done by adding a new class, `MainMenu`,  to instantiate the existing `Window` class with parameters determining game mode behaviour.

Later the format of the page was improved and an instruction blurb added. The current main menu is a `BoxLayout()` implementation of `JPanel`, which is a generic lightweight container on which the game is displayed. The menu is showcased in the following screenshot:

![Screen Shot 2022-04-18 at 1 58 11 PM](https://user-images.githubusercontent.com/91633223/163878075-5e34c510-e333-4e74-b656-8b33f2cf697d.png)

### Added Two-Player Mode
Adding a second player was performed by implementing support for a secondary game mode in which two "snakes" are run in parallel, with alternate keys to control the second snake. This game mode differs on a gameplay level to the original in that the objective becomes to outlast the other player rather than achieve a high score. 

As mentioned in the section above, the `MainMenu` class was implemented to support the selection of a game mode. 

The `KeyboardListener` class controls the handling of keyboard input and inputs for the second snake were added.

The game logic is entirely handled in the `ThreadHadler` class which extends Java's `Thread` class. This is not great design, and if we had used this for our milestone 2 project there would be ample refactorings to be made. For example, a `Snake` class would have been useful in implementing a second snake. However, this refactoring is outside of the scope of this project, so the methods in the `ThreadHadler` class were instead modified as is. A second set of information was implemented for the second snake (a positions array of `Tuple`s, head location, length and direction). A second constructor handling the input of two initial positions and a second mode of the `run` method were created. Most of the methods were modified to handle the second set set of data and handle collisions between the two snakes and an additional helper method was added. The game end condition was also distinguished between the modes of player loss for one player or a tie if the players die at the same time. Various method and variable names were also changed as the original author appears to be French and many names were in partial French of poorly translated.

### Scoreboard and Restart Button
The original game simply paused when a snake collision occurred and the user would have to close the game and restart it if they wished to play again. The user experience was enhanced by adding a 'Game Over' dialog that appeared in case of a collision with the option to restart the game or quit. This was implemented by modifying the existing `stopTheGame()` method to display a `JOptionPane` dialog box. Additionally, this dialog was also configured to display the final score of each round. To calculate the score, two new `score1` and `score2` variables were introduced which were increased by 1 every time the corresponding snake length grew by one. 

<img width="262" alt="Screen Shot 2022-04-18 at 7 27 36 PM" src="https://user-images.githubusercontent.com/91633223/163919932-4fea2f98-de2c-44d7-9d02-3bfa9dc35e9a.png">
<img width="261" alt="Screen Shot 2022-04-18 at 7 28 51 PM" src="https://user-images.githubusercontent.com/91633223/163919936-41ec1483-0f08-480e-be6f-8c4dd05fea3e.png">
<img width="258" alt="Screen Shot 2022-04-18 at 7 30 08 PM" src="https://user-images.githubusercontent.com/91633223/163919938-015fb8ae-3efe-4940-865a-1e78ab618a9d.png">


## Tests 
The unit tests added and the testing protocols used to test game play are described in the following sections.

### Unit Tests
Unit tests were added for `DataOfSquare`, `KeyboardListener`, `SquarePanel`, `Tuple` and `Window` to ensure that none of the in class functionalities were affected by the addition/modifications. All tests were run when code was committed to a pull request or when a pull request was merged.

Additionally a test was added to test the pause functionality. This test would just confirm that pressing the ESC key did evoke the program to go into "pause" state.

All tests are passing as seen below:

```Bash
-------------------------------------------------------
 T E S T S
-------------------------------------------------------
Running test.java.com.snake.game.MainTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.142 sec
Running com.snake.game.SquarePanelTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.692 sec
Running com.snake.game.KeyboardListenerTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 sec
Running com.snake.game.TupleTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 sec
Running com.snake.game.DataOfSquareTest
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 sec
Running com.snake.game.WindowTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.154 sec
Running com.snake.game.PauseTest
Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 sec

Results :

Tests run: 10, Failures: 0, Errors: 0, Skipped: 0
```

### Testing Game Play 
The following test cases were used to verify game play functionality.

#### TC-1: Singleplayer
##### Steps
1. Begin at the main menu
2. Select "One Player" button
	1. Verify that the window closes and a new window opens
	2. Verify that a snake (sequence of black tiles) of length 3 appears in the middle of window and begins moving right
	3. Verify that a food (blue tile) appears in the bottom right.
4. Press the up, left, down and then right arrow keys, leaving a delay between each press
	1. Verify the snake turns upwards, left, downwards and then right with each respective key press
5. Navigate the snake to the food tile
	1. Verify the snake increases in length by one
	2. Verify the food disappears 
	3. Verify a new food appears
6. Navigate the snake to collide with it's body, consume more food to increase length if needed
	1. Verify the game ends
	2. Verify the log message "Player1 died"

##### Result
![Pasted image 20220418163717](https://user-images.githubusercontent.com/18747212/163894335-e307ef4e-d63b-4f62-9aec-5224871f8204.png)

#### TC-2: Twoplayer
##### Steps
1. Begin at the main menu
2. Select "Two Player" button
	1. Verify that the window closes and a new window opens
	2. Verify that a snake (sequence of black tiles) of length 3 appears in the top left quarter of window and begins moving right, this is snake 1
	3. Verify that a snake of length 3 appears in the bottom right quarter of window and begins moving right, this is snake 2
	4. Verify that a food (blue tile) appears in the bottom right.
4. Press the up, left, down and then right arrow keys, leaving a delay between each press
	1. Verify snake 1 turns upwards, left, downwards and then right with each respective key press
4. Press the W, A, S and then D keys, leaving a delay between each press
	1. Verify snake 2 turns upwards, left, downwards and then right with each respective key press
5. Navigate snake 1 to the food tile
	1. Verify the snake increases in length by one
	2. Verify the food disappears 
	3. Verify a new food appears
6. Repeat Step 5. with snake 2 and the new food
7. Navigate snake 1 to collide with it's body, consume more food to increase length if needed
	1. Verify the game ends
	2. Verify the log message "Player1 died"
8. Repeat Steps 1. and 2.
9. Navigate snake 1 to collide with the other snake's body
	1. Verify the game ends
	2. Verify the log message "Player1 died"
10. Repeat Steps 1. and 2.
11. Repeat Steps 7. thru 9. but with snake 2 and verify the log message "Player2 died"
10. Repeat Steps 1. and 2.
11. Navigate the snakes so they collide
	1. Verify the game ends
	2. Verify the log message "Tie"

##### Results
Snake 1 self collision

![image](https://user-images.githubusercontent.com/18747212/163894804-32f1ed8f-8c5c-4fc5-ac63-220277475092.png)

Snake 1 enemy collision

![image](https://user-images.githubusercontent.com/18747212/163894678-bca24024-dead-44ab-a59c-7d14b78c277b.png)

Snake 2 self collision

![image](https://user-images.githubusercontent.com/18747212/163894912-96867e63-8a44-4933-b4f0-e52c72cd7f4d.png)

Snake 2 enemy collision

![image](https://user-images.githubusercontent.com/18747212/163895016-2f7ce2cd-0c77-4915-a815-dec868e0ab19.png)

Tie

![image](https://user-images.githubusercontent.com/18747212/163894490-3c14d752-768a-43ff-85f6-3be384dd1063.png)

Some small enhancements and bugs were also manually tested. For example, the extra grey box was being displayed due to a method call and not a functional problem so it was enough to manually verify that it was no longer being displayed after editing the code. The functionality of the Score feature and Restart button were also manually tested to ensure that the existing application was fully functional and the corresponding scores were being updated correctly. 

## Team work log 
| Member(s)  | Task                                                 | Time Spent |
| ---------- | ---------------------------------------------------- | ---------- |
| All        | Searched for new Java project.                       | 20 mins    |
| Owen & Jai | Added Issues                                         | 10 mins    |
| Karen      | Organized Wiki                                       | 10 mins    |
| Owen       | Setup Maven build script                             | 30 mins    |
| Owen       | Created main menu                                    | 1 hour     |
| Owen       | Setup test framework and debugged headless/GUI issue | 1 hour     |
| Karen      | Added Unit Tests                                     | 1.5 hours  |
| Owen       | Implemented two player game mode                     | 5 hours    |
| Jai        | Game panel debugging                                 | 30 mins    |
| Jai        | Improve Main Menu UI                                 | 2 hours    |
| Owen       | Various PR reviews and fixing git issues             | 2 hours    |
| Karen      | Added pause functionality and test                   | 3 hours    |
| Jai        | Added Scoreboard and Restart Button                  | 2 hours    |
| Owen       | Made windows close on game end                       | 5 mins     |
| Karen      | Added to Wiki                                        | 1 hour     |
| Jai        | Added to Wiki                                        | 1.5 hours  |
| Owen       | Added to Wiki                                        | 2 hours    |
