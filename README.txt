Sudoku Solver using Backtracking and Constraint Propagation

Overview
This project presents a Sudoku Solver that combines the power of Backtracking and Constraint Propagation algorithms.
It reads Sudoku puzzles from a dataset (sudoku.csv), processes them, and automatically generates the correct solution for each puzzle.
By integrating constraint-based reasoning with recursive search, the solver achieves higher accuracy and efficiency.
This project demonstrates how algorithmic optimization can improve real-world problem-solving.

Key Features
Solves 9x9 Sudoku puzzles efficiently
Combines Constraint Propagation and Backtracking for optimized solving
Supports batch solving of puzzles directly from sudoku.csv
Ensures rule validation for rows, columns, and 3x3 subgrids
Displays both unsolved and solved Sudoku grids clearly

Algorithms Used
Backtracking
This is a depth-first search algorithm that fills empty cells one by one.
If a number violates Sudoku rules, the algorithm backtracks to try another number until a valid and complete solution is found.

Constraint Propagation
This method reduces the possible values for each cell before and during backtracking by applying Sudoku rules for rows, columns, and subgrids.
It helps in reducing the search space and improves the solver’s efficiency.

The combination of both methods creates a balanced approach between logical reasoning and systematic search.

Dataset: sudoku.csv
The dataset used in this project contains multiple Sudoku puzzles and their correct solutions.

Columns:
puzzle: Unsolved Sudoku board (81-character string or grid)
solution: Solved Sudoku board (correct final grid)
The notebook reads this dataset, extracts puzzles, and applies the solver to each one.

Project Structure
Import Required Libraries
Loads Python libraries such as NumPy and Pandas for data handling and computation.

Load and Preprocess Dataset
Reads sudoku.csv and converts string-based puzzles into 9x9 grids.
Cleans and reshapes the data if required.

Display Input Puzzle
Prints or visualizes the Sudoku puzzle before solving.

Constraint Propagation Phase
Finds valid numbers for each empty cell and narrows the options before applying backtracking.

Backtracking Solver
Recursively fills all empty cells with valid numbers, validating each step and backtracking when necessary.

Solution Verification and Display
Confirms the correctness of the final puzzle and displays it clearly.

Performance Evaluation 
Measures the time taken to solve multiple puzzles from the dataset.

How to Run
Make sure the following files are in the same directory:
sudoku2.ipynb
sudoku.csv
Open the notebook in Jupyter Notebook or Google Colab.
Run all cells one by one.
The dataset will load, a Sudoku puzzle will appear, the solver will apply both constraint propagation and backtracking, and the final solved Sudoku grid will be displayed.

Example Output
Before Solving:
5 3 0 | 0 7 0 | 0 0 0
6 0 0 | 1 9 5 | 0 0 0
0 9 8 | 0 0 0 | 0 6 0

After Solving:
5 3 4 | 6 7 8 | 9 1 2
6 7 2 | 1 9 5 | 3 4 8
1 9 8 | 3 4 2 | 5 6 7

Educational Objective
This project helps learners:
Understand how Backtracking works in solving problems recursively
Learn the role of Constraint Propagation in optimization
Practice dataset handling in Python using CSV files
Apply algorithmic concepts to a real-world puzzle-solving task

Author
Developed as part of a Sudoku Solver Project to demonstrate how search and logic-based AI techniques can be used for solving constraint-based problems.