# 2D Pong Game
## Description
A simple implementation of the classic 2D Pong game using Pygame, where two players control paddles to hit a ball back and forth on the screen.

## Features
* Simple 2D game with two paddles and a ball
* Players can move paddles up and down to hit the ball
* Ball bounces off paddles and edges of the screen
* Scorekeeping for each player
* Gameplay ends when a player reaches a score of 11

## Tech Stack
* Python 3.8 or higher
* Pygame 2.0 or higher

## Installation Instructions
To run the game, follow these steps:
1. Install Python 3.8 or higher from the official Python website.
2. Install Pygame using pip: `pip install pygame`
3. Clone this repository: `git clone https://github.com/your-username/2d-pong-game.git`
4. Navigate to the project directory: `cd 2d-pong-game`

## Usage Examples
To run the game, execute the following command in the terminal:
```python
python main.py
```
Use the `W` and `S` keys to control the left paddle, and the `Up` and `Down` arrow keys to control the right paddle.

## Project Structure
The project directory contains the following files and folders:
* `main.py`: The main game loop and logic.
* `paddle.py`: The Paddle class definition.
* `ball.py`: The Ball class definition.
* `config.py`: Game configuration settings (e.g., screen size, paddle speed).

## Configuration
The game configuration can be modified in the `config.py` file. For example, to change the screen size, update the `SCREEN_WIDTH` and `SCREEN_HEIGHT` variables:
```python
SCREEN_WIDTH = 800
SCREEN_HEIGHT = 600
```

## Testing Instructions
To run the unit tests, execute the following command in the terminal:
```bash
python -m unittest test_paddle.py test_ball.py
```
Make sure to install the `unittest` module if it's not already installed: `pip install unittest`

## Future Improvements
* Implement a single-player mode with AI-controlled paddle
* Add sound effects for ball bounces and scoring
* Create a menu system for game options and high scores

## Contributing Guidelines
To contribute to this project, fork the repository and submit a pull request with your changes. Make sure to follow the existing code style and formatting conventions.

## License
This project is licensed under the MIT License. See the LICENSE file for details.