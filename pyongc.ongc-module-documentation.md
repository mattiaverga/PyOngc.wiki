The **pyongc.ongc** module provides the base class and methods to access OpenNGC database.

### Classes provided:
* [_Dso_](Dso-class-reference): the main class which describe a single row (object) from OpenNGC database.

### Methods provided:
* _getNeighbors_: Find all neighbors of a object within a user selected range.
* _getSeparation_: Calculate the apparent angular separation between two objects.
* _listObjects_: Query DB for DSObjects with specific parameters.
* _printDetails_: Prints a detailed description of the object in a formatted output.
* _searchAltId_: Search a object in the database using an alternative identifier.
