## Edge Cases
1. Empty config
2. Full config
# Role Type
## Role Structure
3. Role Property AND Behavior ON
4. Role Property AND Behavior OFF
5. Role Inheritance ON
6. Role Inheritance OFF
## Playable
### Players
Naturals always ON

7. Roles ON AND CT:Contains Compartment ON
8. Roles OFF AND CT:Contains Compartment OFF
9. Compartment Types ON AND CompartmentType + children ON
10. Compartment Types OFF AND CompartmentType + CT children OFF
11. Dates ON AND DataType ON
12. Dates OFF

## Dependent (no constraints)
ON Compartments
ON Relationships

## Role Constraints
13. Role Implication ON AND Role Equivalence ON
14. Role Implication OFF
15. Role Prohibition ON
16. Role Prohibition OFF
17. Role Equivalence ON
18. Role Equivalence OFF
19. Group Constraints ON
20. Group Constraints OFF
21. Occurence Constraints ON
22. Occurence Constraints OFF

# Relationships
## Relationship Constraints
Parthood Constraints are not available 

23. Relationship Cardinality ON
24. Relationship Cardinality OFF
25. Intra Relationship Constraints ON
26. Intra Relationship Constraints OFF
27. Inter Relationship Constraints ON
28. Inter Relationship Constraints OFF

# Compartment Types
## Compartment Structure
29. Compartment Properties AND Behavior ON
30. Compartment Properties AND Behavior OFF
31. Compartment Inheritance ON
32. Compartment Inheritance OFF

## Participants
(7. + 8.)

33. Playable by Defining Compartment ON AND Players:Compartments ON
34. Playable by Defining Compartment OFF AND Players:Compartments OFF

# Data Types
35. Data Type Inheritance ON
36. Data Type Inheritance OFF