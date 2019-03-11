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
12. Relationships
13. Relationship_Constraints
14. Relationship_Cardinality
15. Intra_Relationship_Constraints
16. Inter_Relationship_Constraints
17. Compartment_Types
18. Compartment_Structure
19. Compartment_Properties
20. Compartment_Behavior
21. Compartment_Inheritance
22. Contains_Compartments
23. Playable_by_Defining_Compartment
24. Data_Types
25. Data_Type_Inheritance

## Structure
ConfigGenerator:
[1.|2.|3.|4.|5.|6.|7.|8.|9.|10.|11.|12.|13.|14.|15.|16.|17.|18.|19.|20.|21.|22.|23.|24.|25.]

X. [X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]

## Edge Cases
1. [0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0|0]
2. [1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1|1]

## Role Structure
3. [1|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
4. [0|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
5. [X|X|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
6. [X|X|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]

## Playable/Players
7. [X|X|X|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|1|X|X|X]
8. [X|X|X|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|0|X|X|X]

//todo
9. [X|X|X|X|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
10. [X|X|X|X|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]

11. [X|X|X|X|X|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
12. [X|X|X|X|X|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]

## Role Constraints
13. [X|X|X|X|X|X|1|X|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
14. [X|X|X|X|X|X|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
15. [X|X|X|X|X|X|X|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
16. [X|X|X|X|X|X|X|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
17. [X|X|X|X|X|X|X|X|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
18. [X|X|X|X|X|X|X|X|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
19. [X|X|X|X|X|X|X|X|X|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
20. [X|X|X|X|X|X|X|X|X|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
21. [X|X|X|X|X|X|X|X|X|X|1|X|X|X|X|X|X|X|X|X|X|X|X|X|X]
22. [X|X|X|X|X|X|X|X|X|X|0|X|X|X|X|X|X|X|X|X|X|X|X|X|X]