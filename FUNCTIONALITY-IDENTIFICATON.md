| SI. No. | Function Signature                                                   | Description                              | Portable Tools              | Segment   |
| ------- | -------------------------------------------------------------------- | ---------------------------------------- | --------------------------- | --------- |
| 1       | `FireStation* createFireStationNode(const char code[], const char name[], int capacity, const char location[]);` | Create a new FireStation node           | Struct, Arrays, Strings     | resident     |
| 2       | `FireStation* insertFireStation(FireStation* root, const char code[], const char name[], int capacity, const char location[]);` | Insert a FireStation node into the tree | Struct, Pointers, Recursion | resident     |
| 3       | `FireStation* searchFireStationByCode(FireStation* root, const char code[]);` | Search for a FireStation by code         | Struct, Strings            | resident     |
| 4       | `void displayNamesAndCodes(FireStation* root);`                       | Display names and codes of FireStations  | Struct, Recursion          | resident          |
| 5       | `void printFireStations(FireStation* root);`                          | Print information about FireStations     | Struct, Recursion          | resident         |
| 6       | `void freeFireStationTree(FireStation* root);`                        | Free memory allocated for FireStation tree | Struct, Recursion         | resident     |
| 7       | `void runFireStationMenu();`                                         | Run a menu for FireStation operations    | N/A                        | Resident  |
| 8       | `void updateFireStationByCode(FireStation* root, const char code[]);` | Update FireStation information by code  | Struct, Recursion          | resident     |
| 9       | `FireStation* findMinFireStation(FireStation* node);`                 | Find the node with the minimum value     | Struct, Recursion          | resident          |
| 10      | `FireStation* deleteFireStationByCode(FireStation* root, const char code[]);` | Delete a FireStation node by code   | Struct, Pointers, Recursion | resident        |
| 11      | `void printFireStationsWithinRange(FireStation* root, int minCapacity, int maxCapacity);` | Print FireStations within a capacity range | Struct, Recursion       | resident         |
| 12      | `void printFireStationsWithinRangeHelper(FireStation* root, int minCapacity, int maxCapacity);` | Helper function for printing within range | Struct, Recursion      | resident          |
| 13      | `int* computeLPS(const char* pattern);`                               | Compute the Longest Prefix Suffix array | Arrays                    | resident         |
| 14      | `FireStation* searchFireStationByNameKMP(FireStation* root, const char name[]);` | Search for a FireStation by name using KMP | Struct, Strings, KMP Algorithm | resident          |
| 15      | `Officer* createOfficerNode(int id, const char name[], const char rank[]);` | Create a new Officer node               | Struct, Arrays, Strings    | President |
| 16      | `Officer* insertOfficer(Officer* root, int id, const char name[], const char rank[]);` | Insert an Officer node into the tree | Struct, Pointers, Recursion | President |
| 17      | `Officer* searchOfficerById(Officer* root, int id);`                  | Search for an Officer by ID             | Struct, Recursion          | President |
| 18      | `void displayOfficerNamesAndIds(Officer* root);`                      | Display names and IDs of Officers       | Struct, Recursion          | President |
| 19      | `void printOfficers(Officer* root);`                                 | Print information about Officers         | Struct, Recursion          | President |
| 20      | `void freeOfficerTree(Officer* root);`                               | Free memory allocated for Officer tree  | Struct, Recursion          | President |
| 21      | `void runOfficerMenu();`                                             | Run a menu for Officer operations        | N/A                        | President |
| 22      | `void graphMenu();`                                                  | Run a menu for graph-related operations  | N/A                        | firefighter  |
| 23      | `void fireStationMenu();`                                            | Run a menu for FireStation operations    | N/A                        | firefighte  |
| 24      | `void officerMenu();`                                                | Run a menu for Officer operations        | N/A                        | firefighte  |
| 25      | `Officer* deleteOfficerById(Officer* root, int id);`                 | Delete an Officer node by ID            | Struct, Pointers, Recursion |firefighte|
| 26      | `Officer* findMinOfficer(Officer* node);`                            | Find the node with the minimum value     | Struct, Recursion          |firefighte|
| 27      | `void updateOfficerById(Officer* root, int id);`                    | Update Officer information by ID        | Struct, Recursion          | President |
