## Introduction
Our previous projects chosen for milestone 1 and 2 did not contain many bugs or opportunities for new feature implementations. After exploring several projects, we chose this Snake game written in Java. We were able to identify bugs and potential new features from inspecting the issue tracker of the original repository, inspecting the code, and executing the game ourselves.

The project is a java-based implementation of the classic snake game with a user controlled snake with the objective of eating food blocks. Every time the snake collides with the food block, the length of the snake increases by one, and the game ends if the snake collides with itself.
 

## Selected Issues (Feature/Bug)
Since this was a relatively small project, we brainstormed ideas on how we could enhance the game and remove bugs. Some of the issues identified were simple to fix but some features such as the two-player mode and pause functionality required a significant amount of time to implement. Below are the features/bugs that were selected and the responsible team member for each implementation:
* Pause Functionality - Karen
* Extra Grey Boxes Bug - Jai
* Added Main Menu - Owen
* Main Menu Arrangement - Jai
* Two-player Mode - Owen
* ...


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

### Added Two-Player Mode


### Added Main Menu
Originally, the game did not have a main menu. When the game was launched, it opened a panel with the game already being started but with the addition of the two-player mode, it made sense to add a menu where the user could select a game mode and a place to provide them with instructions on the new features. **_***Implementation details here***_**

The current main menu is a `BoxLayout()` implementation of `JPanel`, which is a generic lightweight container on which the game is displayed. The menu is showcased in the following screenshot:

![Screen Shot 2022-04-18 at 1 58 11 PM](https://user-images.githubusercontent.com/91633223/163878075-5e34c510-e333-4e74-b656-8b33f2cf697d.png)


## Tests 
Unit tests were added for DataOfSquare, KeyboardListener, SquarePanel, Tuple and Window to ensure that none of the in class functionalities were affected by the addition/modifications. All tests were run when code was committed to a pull request or when a pull request was merged.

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
| Karen      | Added pause functionality and test                   | 3 hours    |
| Karen      | Added to Wiki                                        | 1 hour     |
| Jai        | Added to Wiki                                        | 1 hour     | 

