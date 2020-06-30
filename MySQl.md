# CONSTRAINTS
NOT NULL |
UNIQUE | 
PRIMARY KEY |
FOREIGN KEY |
CHECK |
DEFAULT |

# FOREIGN KEY
A foreign key relationship allows you to declare that an index in one table is related to an index in another. It also allows you to place constraints on what may be done to the tables in the relationship. The database enforces the rules of this relationship to maintain referential integrity.
#CASCADING
ON DELETE NO ACTION
ON DELETE CASCADE 
ON DELETE SET NULL
 

# AUTO_INCREEMENT
an AUTO_INCREMENT column must be defined as part of an index such that it is possible to perform the equivalent of an indexed SELECT MAX(ai_col) lookup on the table to obtain the maximum column value.

#CASCADING