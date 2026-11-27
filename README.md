
# PLP Python Week 6 Assignment

## Assignment: Safe Functions

### Files

- safe_tools.py: Contains three safe functions for division, number conversion, and dictionary lookup using try and except.

- README.md: Provides information about this assignment and explains error handling.

### Why can the if check not catch abc on its own?

An if statement does not automatically catch errors that happen when converting text into a number. When Python tries to convert "abc" using int(), it raises a ValueError. We use try and except to catch that error and return a helpful message instead of crashing.
