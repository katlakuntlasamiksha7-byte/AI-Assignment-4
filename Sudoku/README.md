README: Sudoku Solver using Backtracking (CSP)

Problem

Solve a 9×9 Sudoku puzzle where empty cells are represented by 0.

Rules of Sudoku:

- Each row must contain digits from 1 to 9 without repetition  
- Each column must contain digits from 1 to 9 without repetition  
- Each 3×3 subgrid must contain digits from 1 to 9 without repetition  

CSP Formulation

Variables

Each empty cell in the 9×9 Sudoku board

Domains

Each variable can take values from 1 to 9

Constraints

- No duplicate numbers in any row  
- No duplicate numbers in any column  
- No duplicate numbers in any 3×3 subgrid  

Approach Used

Backtracking:

- Find an empty cell in the board  
- Try placing numbers from 1 to 9  
- Check if the number is valid:
  - Not present in the same row  
  - Not present in the same column  
  - Not present in the corresponding 3×3 subgrid  
- If valid, assign the number and move to next empty cell  
- If not valid, try the next number  
- If no number works, backtrack to previous cell  
- Continue until the board is completely filled  

Conclusion

This program uses Backtracking (a CSP technique) to solve the Sudoku puzzle by systematically trying possible values and ensuring all constraints are satisfied.
