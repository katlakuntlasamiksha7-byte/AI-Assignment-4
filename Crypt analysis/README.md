README: Cryptarithmetic Puzzle using CSP

Problem

Solve the puzzle:

  T W O
+ T W O
---------
F O U R

Each letter represents a unique digit (0–9).

Conditions:

- No two letters have the same digit  
- Leading letters (T, F) cannot be zero  
- The arithmetic equation must be correct  

CSP Formulation

Variables

T, W, O, F, U, R

Domains

Each variable can take values from 0–9

Constraints

- All letters must have different digits  
- T ≠ 0, F ≠ 0  
- 2 × (TWO) = FOUR  

Approach Used

Brute Force with Permutations:

- Generate all possible digit combinations using permutations  
- Assign digits to letters  
- Skip cases where T or F is zero  
- Form numbers TWO and FOUR  
- Check if 2 × TWO = FOUR  
- If valid, print the solution and stop  
- Otherwise, continue checking  

Conclusion

This program solves the cryptarithmetic puzzle by checking all possible combinations and selecting the one that satisfies all constraints.
