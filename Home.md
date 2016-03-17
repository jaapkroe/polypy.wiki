Welcome to the polypy wiki!

## Improper dihedral analysis

An improper dihedral angle is calculated for atoms which are connected to more than 3 other atoms. A system composed of one central atom and three neighbors, eg. a sp^2^ carbon atoms in a hexagonal ring, has thus 3 possible improper dihedrals. An atom with four neighbors, eg. a sp^3^ carbon atom in a diamond lattice, has thus 12 possible improper dihedral angles. 

The extensive output lists all dihedrals associated with a central atom for the individual (sub-)system. If an atom is 4-fold coordinated or more, each subsystem is printed. Thus, a 4-fold system has 4 lines each starting with the central id, of the system and followed by the ids of the three neighbors. All improper angles are listed and an average value is printed out as last value.

Care must be taken if the improplimit keyword is used. This calculates all dihedrals which are over a certain limit. Thus, it will not directly correspond to the amount of atoms with a distinct improper value.

