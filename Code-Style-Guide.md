At a minimum we agree to adhere to the following code formatting rules:

1. Camel or snake case shall be used for module, function, and variable names.
2. Function names shall be verb phrases that describe the way in which they transform their input(s) and/or their side effects.
3. Variable names shall be noun phrases that describe their semantic relevance to their surrounding scope.
4. Names should be as short as possible while still conveying all relevant information; when in doubt, err on the side of longer, more descriptive names.
5. Avoid single character names that carry no information in all but the most trivial of situations (e.g. private helper functions); even then, consider using more meaningful names.
6. Declare variable names with the most restrictive scope possible (e.g. with the let keyword when declaring the iterator variable in a for loop)
7. No line shall exceed 120 columns of characters (exception for SQL queries and strings containing html).
8. Whenever possible, a functional, lambda syntax should be preferred over blocks.
9. Class, function, and statement blocks shall be opened on the same line as their declarations.
10. Vertical white space should be kept to a minimum, and be used to signify the separation of logical units (classes, functions, control flow, etc.)
11. Comments should be kept to a minimum, and describe the _intention_ of a statement or expression _if it is not already apparent_.
12. Logical units (classes, functions, statement blocks) should be short, and be concerned with changing one part of the system.
13. Commenting out code is strongly discouraged. Instead code should either be immediately put where it belongs or deleted.
14. Do not write dead code; every function written must be used and every condition must be possible to execute.
15. Indent code appropriately.
16. Helper functions should appear close to (and ideally directly after) the definition(s) of the functions that rely on it.

This document should be updated at regular intervals as new considerations become apparent.