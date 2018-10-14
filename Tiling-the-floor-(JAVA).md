Java Assignment 1 – Tiling the Floor

Problem statement
Your task is to tile a square bathroom ﬂoor with alternating black and white tiles (To simplify, here you
take black tile as character ‘X’ and white floor as ‘O’). The ﬂoor dimensions are length x length.

Step 1: Determine the inputs and outputs. The inputs are the ﬂoor dimensions (length × length). The
output is a tiled ﬂoor.
You must take input from user using inbuilt class JOptionPane. Google it.

Step 2: Break down the problem into smaller tasks. A natural subtask is to lay one row of tiles. If you can
solve that task, then you can solve the problem by laying one row next to the other, starting from a wall,
until you reach the opposite wall. How do you lay a row? Start with a tile at one wall. If it is white, put a
black one next to it. If it is black, put a white one next to it. Keep going until you reach the opposite wall
(end of length).

For help, Pseudocode:
Place a black tile (‘X’) in the northwest corner.
While the floor is not yet filled, repeat the following steps:
Repeat this step ‘length’ times:
Place a tile east of the previously placed tile.
If the previously placed tile was white, pick a black one;
otherwise, a white one.
Locate the tile at the beginning of the row that you just placed. If there is space to the south,
place a tile of the opposite color below it.