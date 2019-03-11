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
9. Dates ON 
10. Dates OFF
11. Compartment Types ON AND CompartmentType + children ON
11. Compartment Types OFF AND CompartmentType + CT children OFF

## Dependent (no constraints)
ON Compartments
ON Relationships

## Role Constraints
12. Role Implication ON AND Role Equivalence ON
13. Role Implication OFF
14. Role Prohibition ON
15. Role Prohibition OFF
16. Role Equivalence ON
17. Role Equivalence OFF
18. Group Constraints ON
19. Group Constraints OFF
20. Occurence Constraints ON
21. Occurence Constraints OFF

# Relationships
## Relationship Constraints
Parthood Constraints are not available 

22. Relationship Cardinality ON
23. Relationship Cardinality OFF
24. Intra Relationship Constraints ON
25. Intra Relationship Constraints OFF
26. Inter Relationship Constraints ON
27. Inter Relationship Constraints OFF

# Compartment Types
## Compartment Structure
28. Compartment Properties AND Behavior ON
29. Compartment Properties AND Behavior OFF
30. Compartment Inheritance ON
31. Compartment Inheritance OFF

## Participants
(7. + 8.)

32. Playable by Defining Compartment ON AND Players:Compartments ON
33. Playable by Defining Compartment OFF AND Players:Compartments OFF

# Data Types
34. Data Type Inheritance ON
35. Data Type Inheritance OFF


# Config Bits

ConfigGenerator:
[1|2|3|4|5|6|7|8|9|10|11|12|13|14|15|16|17|18|19|20|21|22|23|24|25|26|27]

1. Role_Structure
2. Role_Properties
3. Role_Behavior
4. Role_Inheritance
5. Players
6. Naturals
7. Roles
8. Compartments
9. Dates
10. Role_Constraints
11. Role_Implication
12. Role_Prohibition
13. Role_Equivalence
14. Group_Constraints
15. Occurrence_Constraints
16. Relationships
17. Relationship_Constraints
18. Relationship_Cardinality
19. Intra_Relationship_Constraints
20. Inter_Relationship_Constraints
21. Compartment_Types
22. Compartment_Structure
23. Compartment_Properties
24. Compartment_Behavior
25. Compartment_Inheritance
26. Data_Types
27. Data_Type_Inheritance