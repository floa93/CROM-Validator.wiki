# Config Bits
## Explanation
1. Role_Properties
2. Role_Behavior
3. Role_Inheritance
4. Roles
5. Compartments
6. Dates
7. Role_Implication
8. Role_Prohibition
9. Role_Equivalence
10. Group_Constraints
11. Occurrence_Constraints
12. Relationship_Cardinality
13. Intra_Relationship_Constraints
14. Inter_Relationship_Constraints
15. Compartment_Types
16. Compartment_Structure
17. Compartment_Properties
18. Compartment_Behavior
19. Compartment_Inheritance
20. Contains_Compartments
21. Playable_by_Defining_Compartment
22. Data_Types
23. Data_Type_Inheritance

## Structure
ConfigGenerator:
[1.|2.|3.|4.|5.|6.|7.|8.|9.|10.|11.|12.|13.|14.|15.|16.|17.|18.|19.|20.|21.|22.|23.]

X. [X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]

## Edge Cases
1. [0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0]
2. [1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1]

## Role Structure
3. [1|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
4. [0|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
5. [X|X|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
6. [X|X|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]

## Playable/Players
7. [X|X|X|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|1|X|X|X]
8. [X|X|X|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|0|X|X|X]

//todo
9. [X|X|X|X|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
10. [X|X|X|X|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
//todo
11. [X|X|X|X|X|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|1|X]
12. [X|X|X|X|X|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]

## Role Constraints
13. [X|X|X|X|X|X|1|X|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
14. [X|X|X|X|X|X|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
15. [X|X|X|X|X|X|X|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
16. [X|X|X|X|X|X|X|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
17. [X|X|X|X|X|X|X|X|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
18. [X|X|X|X|X|X|X|X|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
19. [X|X|X|X|X|X|X|X|X|1|X|X|X|X|X|X|X|X|X|X|X|X|X]
20. [X|X|X|X|X|X|X|X|X|0|X|X|X|X|X|X|X|X|X|X|X|X|X]
21. [X|X|X|X|X|X|X|X|X|X|1|X|X|X|X|X|X|X|X|X|X|X|X]
22. [X|X|X|X|X|X|X|X|X|X|0|X|X|X|X|X|X|X|X|X|X|X|X]

## Relationship Constraints
23. [X|X|X|X|X|X|X|X|X|X|X|1|X|X|X|X|X|X|X|X|X|X|X]
24. [X|X|X|X|X|X|X|X|X|X|X|0|X|X|X|X|X|X|X|X|X|X|X]
25. [X|X|X|X|X|X|X|X|X|X|X|X|1|X|X|X|X|X|X|X|X|X|X]
26. [X|X|X|X|X|X|X|X|X|X|X|X|0|X|X|X|X|X|X|X|X|X|X]
27. [X|X|X|X|X|X|X|X|X|X|X|X|X|1|X|X|X|X|X|X|X|X|X]
28. [X|X|X|X|X|X|X|X|X|X|X|X|X|0|X|X|X|X|X|X|X|X|X]

# Compartment Structure
29. [X|X|X|X|X|X|X|X|X|X|X|X|X|X|1|1|1|1|X|X|X|X|X]
30. [X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|0|0|X|X|X|X|X]
31. [X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|1|X|X|X|X]
32. [X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|0|X|X|X|X]
33. TODO
34. TODO
35. [X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|1|1]
36. [X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|0]