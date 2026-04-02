README: Telangana Map Coloring using CSP

Problem

Color the districts of Telangana such that no two neighboring districts have the same color.

Each district must be assigned a color from the given list.

Available Colors:

Red, Green, Blue

Conditions:

- No two adjacent districts can have the same color  
- Every district must be assigned exactly one color  

CSP Formulation

Variables

All districts of Telangana:
Adilabad, Komaram Bheem, Mancherial, Nirmal, Nizamabad, Kamareddy, Medak, Sangareddy, Vikarabad, Rangareddy, Hyderabad, Medchal, Siddipet, Jangaon, Warangal, Hanamkonda, Mahabubabad, Khammam, Bhadradri, Peddapalli, Karimnagar, Jagitial, Rajanna, Nalgonda, Suryapet, Yadadri, Mahabubnagar, Narayanpet, Wanaparthy, Nagarkurnool, Jogulamba, Mulugu, Jayashankar

Domains

Each district can take one of the colors: Red, Green, Blue

Constraints

- Neighboring districts must not have the same color  
- Example:
  - Adilabad ≠ Komaram Bheem, Nirmal  
  - Hyderabad ≠ Rangareddy, Medchal  
  - Warangal ≠ Jangaon, Hanamkonda  
  - (similar constraints apply for all districts)

Approach Used

Backtracking:

- Start with an empty assignment  
- Select an unassigned district  
- Try assigning a color from available colors  
- Check if the assignment is valid using constraints  
- If valid, assign and move to the next district  
- If not valid, try another color  
- If no color works, backtrack to previous district  
- Continue until all districts are colored  

Conclusion

This program uses Backtracking (a CSP technique) to color the Telangana map such that no neighboring districts share the same color while satisfying all constraints.
