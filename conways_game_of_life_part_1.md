# Java Programming Assignment: Conway's Game of Life

## Overview

In this assignment, you will implement a single-generation simulator for Conway's Game of Life, a cellular automaton devised by mathematician John Conway in 1970. You will write a Java program that reads a grid, applies the Game of Life rules once, and outputs the next generation.

## Background

The Game of Life is played on a two-dimensional grid of cells. Each cell can be in one of two states: **alive** (`O`) or **dead** (`.`). The grid evolves in discrete time steps called generations, where the next state of each cell is determined by its current state and the states of its eight neighbors (horizontal, vertical, and diagonal).

## The Rules

For each cell in the grid, count the number of live neighbors (out of the 8 surrounding cells). Then apply these rules to determine the cell's state in the next generation:

1. **Survival**: A live cell with 2 or 3 live neighbors stays alive
2. **Death by isolation**: A live cell with fewer than 2 live neighbors dies
3. **Death by overcrowding**: A live cell with more than 3 live neighbors dies
4. **Birth**: A dead cell with exactly 3 live neighbors becomes alive
5. **Stasis**: All other dead cells remain dead

## Grid Topology

Your implementation must use **wraparound** (toroidal) topology, meaning:
- Cells on the top edge have cells from the bottom edge as neighbors
- Cells on the left edge have cells from the right edge as neighbors
- Corner cells wrap around both horizontally and vertically

## Input Format

Your Java program should accept input in one of two ways:
1. From a file specified as a command-line argument (`args[0]`)
2. From standard input (`System.in`) if no command-line argument is provided

The input consists of a rectangular grid where:
- `O` (uppercase letter O) represents a live cell
- `.` (period) represents a dead cell
- The grid must be at least 2×2 in size
- All rows must have the same length

## Output Format

Print the next generation of the grid to standard output (`System.out`), using the same format as the input (`O` for live cells, `.` for dead cells).

## Error Handling

Your program must validate the input and exit with an error message if:
- The file cannot be opened (catch `FileNotFoundException`)
- Invalid characters are present (anything other than `O`, `.`, or line endings)
- Rows have inconsistent lengths
- The grid is smaller than 2×2

Error messages should be printed to standard error (`System.err`) and should include the program name. Use `System.exit(1)` to terminate the program with an error status.

## Example Usage

### Compilation
```bash
javac GameOfLife.java
```

### Execution with File Input
```bash
java GameOfLife input.txt
```

### Execution with Standard Input
```bash
java GameOfLife < input.txt
cat input.txt | java GameOfLife
```

## Examples

### Example 1: The Blinker (Period-2 Oscillator)

**Input:**
```
.....
..O..
..O..
..O..
.....
```

**Output:**
```
.....
.OOO.
.....
.....
.....
```

**Explanation:** Three vertical cells become three horizontal cells.

---

### Example 2: The Block (Still Life)

**Input:**
```
......
..OO..
..OO..
......
```

**Output:**
```
......
..OO..
..OO..
......
```

**Explanation:** The 2×2 block is stable; each live cell has exactly 3 neighbors (including the other 3 cells in the block).

---

### Example 3: Death by Isolation

**Input:**
```
O.....
......
......
```

**Output:**
```
......
......
......
```

**Explanation:** The single live cell has 0 neighbors and dies.

---

### Example 4: Birth Pattern

**Input:**
```
OO.
O..
...
```

**Output:**
```
OO.
OO.
...
```

**Explanation:** 
- Top-left stays alive (2 neighbors)
- Top-middle stays alive (2 neighbors)
- Bottom-left stays alive (2 neighbors)
- Bottom-middle becomes alive (3 neighbors: top-left, top-middle, bottom-left)

---

### Example 5: Wraparound Behavior

**Input:**
```
O...O
.....
.....
.....
O...O
```

**Output:**
```
.....
.....
..O..
.....
.....
```

**Explanation:** 
- The four corner cells each have 2 neighbors (the other corners via wraparound)
- They die due to isolation (only 2 neighbors, not enough)
- The center cell has exactly 3 neighbors (wait, let me recalculate...)

Actually, let me provide a clearer wraparound example:

**Input:**
```
O.O
...
O.O
```

**Output:**
```
...
OOO
...
```

**Explanation:** 
- Due to wraparound, the center cell (middle row, middle column) has 4 corner neighbors
- All four corner cells die (each has only 3 neighbors, but they're alive so need 2-3)
- The three cells in the middle row are born (each has exactly 3 neighbors)

---

### Example 6: The Glider (Spaceship - showing first step only)

**Input:**
```
.........
...O.....
....O....
..OOO....
.........
.........
```

**Output:**
```
.........
.........
..O.O....
...OO....
...O.....
.........
```

**Explanation:** The glider pattern shifts and rotates, eventually moving diagonally across the grid.

## Implementation Requirements

1. Create a class named `GameOfLife` with a `public static void main(String[] args)` method
2. Read and validate the input grid using appropriate Java I/O classes:
   - Use `Scanner` or `BufferedReader` to read the input
   - Use `FileReader` for file input
   - Use `System.in` for standard input
3. Store the grid using a suitable data structure (e.g., `ArrayList<ArrayList<Character>>` or `char[][]`)
4. Implement neighbor counting with wraparound logic
5. Apply the Game of Life rules to generate the next state
6. Output the resulting grid using `System.out.println()`
7. Handle all error cases appropriately with try-catch blocks

## Java-Specific Tips

- Use `try-catch` blocks to handle `FileNotFoundException` and `IOException`
- Consider using `Scanner.hasNextLine()` to read input line by line
- Remember that `String.charAt(i)` returns a `char` for character access
- Use `ArrayList` for dynamic grid sizing or calculate dimensions first for array allocation
- Be careful with `\r\n` (Windows) vs `\n` (Unix) line endings
- The program name in error messages can be obtained from `args[0]` or hardcoded as `"GameOfLife"`

## General Algorithm Tips

- Process the entire grid to create the next generation **before** modifying any cells (you need to read from the current generation and write to a new grid)
- Be careful with edge cases at the borders - remember to wrap around
- Test with the provided examples to verify your implementation
- Consider what happens with very small grids (2×2, 2×3, etc.)

## Grading Criteria

- Correctness: Program produces correct output for all valid inputs
- Error handling: Properly validates input and reports errors
- Code quality: Clean, readable, well-organized code
- Edge cases: Handles wraparound and boundary conditions correctly

## Submission

Submit your `GameOfLife.java` file and a README explaining how to compile and run your program.

Good luck!
