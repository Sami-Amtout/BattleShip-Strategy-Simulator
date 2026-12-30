# Battleship Strategy Simulator

**Java | Grid Traversal | Stateful Algorithms | Unit Testing (AssertJ)**

An educational Java simulation of the board game Battleship. The project implements a deterministic grid traversal strategy, a partially randomized ship placement policy, and a game configuration that compares the custom player against the course framework's randomized opponent.

## Project highlights

- Implemented a stateful strategy through the `BattleshipStrategy` interface using a pair of coordinate counters.
- Enumerated the entire 10 × 10 game board without repeated coordinates during the first 100 calls.
- Combined four fixed ship positions with a randomized starting position for the submarine.
- Wrote six unit-test methods covering the initial coordinate, sequential traversal, controlled random placement, strategy metadata, and new-game behavior.

## How the strategy works

`MyStrategy` maintains two integer counters. Each call returns the current coordinate, advances the first counter, and advances the second counter when the first reaches 10.

For example, the returned coordinate sequence begins:

```text
(0,0), (1,0), (2,0), ... (9,0), (0,1), (1,1), ... (9,9)
```

For the modeled 10 × 10 board, the first 100 calls enumerate all 100 coordinate pairs exactly once. This is a property of the counter logic, not a measured win-rate result. Each call requires constant time and constant additional storage; traversing the full board takes linear time in the number of board cells.

Ship placement uses a fixed configuration for four pieces and independently chooses a random integer in the range 0–4 for each starting coordinate of the submarine. A new game resets the counters to zero.

## Repository navigation

| File | Purpose |
| --- | --- |
| [MyStrategy.java](MyStrategy.java) | Coordinate traversal, game state reset, placement policy |
| [BattleshipGame.java](BattleshipGame.java) | Connects the custom strategy and baseline random opponent to the game |
| [Application.java](Application.java) | Launcher for the course Greenfoot environment |
| [MyStrategyTest.java](MyStrategyTest.java) | Six source-level unit test methods using the course framework and AssertJ |
| [package.bluej](package.bluej) | BlueJ project metadata and test-class association |

The original flat Java layout is deliberately retained because the BlueJ project references its classes directly.

## Validation

| Test method | Intended check |
| --- | --- |
| `testNextShot` | First coordinate is (0, 0) |
| `testShots` | First ten coordinates progress from (0, 0) to (9, 0) |
| `testPlaceShips` | Four expected piece positions when the random values are controlled |
| `testCanPLayDeviously` | Strategy obeys the framework's non-devious play setting |
| `testGetName` | Player identifier |
| `testNewGame` | Expected counters after starting a game and making the first move |

The six tests are present in the source. The original course framework is not bundled with the repository, so a fresh test execution, measured coverage, and gameplay performance are not reported here.

## Run locally

This project was developed in the Virginia Tech Java/BlueJ course environment. It depends on `student.micro.battleship`, `student.micro.GreenfootApplication`, `student.util.Random`, and (for tests) AssertJ and `student.micro.TestCase`.

1. Clone the repository:
   ```bash
   git clone https://github.com/Sami-Amtout/BattleShip-Strategy-Simulator.git
   ```
2. Open the project directory in the original course-compatible BlueJ/Greenfoot environment with the required libraries configured.
3. Compile the project and launch `Application`.
4. Run `MyStrategyTest` using the course test runner.

There is no standalone Maven or Gradle build supplied. Standard Java alone is not sufficient to run the game.

## Scope and limitations

The player uses a fixed enumeration order; it does not adapt its sequence to previous game results. Board size is hard-coded to 10, and the strategy assumes the game engine ends or resets play before a 101st move. The repository does not include simulated tournament outcomes, win-rate comparisons, or evidence of optimal play.

**Author:** Sami Amtout
