README: Map Coloring Problem using CSP

Problem

Color the map of Australia such that no two neighboring states have the same color.

States:

WA, NT, Q, SA, NSW, V, T

Available Colors:

Red, Green, Blue

Conditions:

- No two adjacent states can have the same color  
- Each state must be assigned one color  

CSP Formulation

Variables

WA, NT, Q, SA, NSW, V, T

Domains

Each variable can take one of the colors: Red, Green, Blue

Constraints

- Neighboring states must not share the same color  
- Example:
  - WA ≠ NT, SA  
  - NT ≠ WA, SA, Q  
  - SA ≠ WA, NT, Q, NSW, V  
  - (and so on for all neighbors)

Approach Used

Backtracking:

- Start with an empty assignment  
- Select an unassigned state  
- Try assigning a color from the available colors  
- Check if the assignment is valid using constraints  
- If valid, move to the next state (recursive call)  
- If not valid, try another color  
- If no color works, backtrack to previous state  
- Continue until all states are assigned  

Conclusion

This program uses Backtracking (a CSP technique) to assign colors to all states while satisfying the constraint that no neighboring states share the same color.
