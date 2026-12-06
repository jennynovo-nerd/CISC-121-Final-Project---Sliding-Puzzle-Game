## Demo video: https://youtu.be/Z9d7zATXq-A

# Sliding Puzzle Game
# CISC 121 Final Project, Jennifer Novo, Queen's University
## Description:
An interactive sliding tile puzzle built in Python with Gradio. Players can upload their own photo, which is cropped, cut into tiles, and shuffled. They then slide the tiles back into place by clicking them. If no photo is uploaded, the app uses a sky-and-clouds picture that I drew with code.

## Features:
- Upload your own image (or use the default background)
- Three puzzle sizes: 3x3, 4x4, and 5x5
- Three difficulty levels (Easy, Medium, Hard) that change how scrambled the puzzle starts
- Click a tile next to the blank space to slide it
- Move counter and a live timer that stops when you win
- Status messages for invalid moves and for winning
- Moves are blocked after the puzzle is solved until you press New game

## Installation Instructions and Running the Application:
1. Click the open in Colab button
2. Choose runtime -> run all
3. Wait for the last cell to finish, the puzzle will appear below
4. Follow the instructions on how to play

## How to Play:
1. (Optional) Upload your own picture
2. Choose a puzzle size and a difficulty
3. Press 'New Game', the picture is cut into tiles and shuffled
4. Click a tile next to the blank space to slide it into the gap
5. Rebuild the picture, the timer stops and a win message appears when you finish
6. Press 'New Game' to play again

## How It Works
- The board is stored as a list, where 0 is the blank
- The puzzle is shuffled by making random legal moves from the solved board, so every puzzle can be solved
- A click's pixel position is converted to a board index, and the tile moves only if it is next to the blank
- The game state (image, board, moves, start time) is stored in a dictionary between clicks

## Lessons Learned
Throughout this project, I took away several important lessons. First, I learned that my code must shuffle the puzzle using only legal moves. A random shuffle can produce a puzzle that is impossible to solve, so I start from the solved board and make random legal moves, which guarantees that every puzzle can be solved. Second, I learned that Gradio forgets variables after each click, so the board, image, move count, and start time are stored in a state dictionary that passes in and out of every function. Lastly, I learned the importance of testing after every change. At first, I did not test until I was about halfway through writing the code, and when I finally did, I found an error without any idea where it came from. After that, I tested each function right after I wrote it.

## Opportunities
In the future, there are many more features I would like to add to this game. I originally tried to add a "Hint" button, but I removed it because it was too complex, so I would like to bring it back once I understand how to implement the algorithm. I would also add a "Give Up" button that shows the solved picture, and a ranking system where players can compare their scores with people around the world. Furthermore, I would add larger grid sizes to give players more variety, and I would deploy the app so anyone can play it without opening Colab.

## Wins
I experienced many wins throughout this project. First, I am glad that I solved the shuffle problem by making random legal moves from the solved board. This was frustrating at the start because I had to fix multiple errors in my code, but I am happy that it eventually worked. I am also proud that I was able to implement the timer. It was a last-minute addition, and I was not sure whether it would be too complicated, but I got it working. Overall, I am glad that I was able to handle the edge cases, such as clicking a tile that cannot move or clicking after the puzzle is solved.
