## Multi-Fanout Kernighan-Lin Hypergraph Bi-Partitioning ##
## Ameer M.S. Abdelhadi ; ameer.abdelhadi@gmail.com      ##
## The University of British Columbia  ( UBC )   2011    ##

## Problem Definition: ##

An enhanced version of the Kernighan-Lin based bi-partitioning algorithm for circuits with multi-fanout nets (nets that connect more than two nodes).

#### Objectives: ####
Minimize the number of nets that connect blocks in the two partitions, while keeping the same size partitions (or differing by at most 1 if the number of blocks is odd).
This means that each net (even a multi-fanout net) contributes either 0 or 1 to the total crossing count, never more than this.
A net contributes 1 to the crossing count if it connects cells that fall in both partitions.

A simple implementation of the K&L algorithm for circuits with multi-terminal nets may not work well.
Consider a net that connects 10 nodes. Suppose that, in the initial partition, eight of those nodes are in Partition A.
According to the simple Gain equation, moving any of the nodes would have no impact on the Gain (considering only this net), and thus, moving any of the nodes would be considered "equal".
Yet, clearly, it would be better to move one of the two nodes from Partition B to Partition A (in the hopes that the final remaining node can be moved later).

#### input circuit format: ####
The first line contains 4 values:
1. the number of cells to be placed.
2. the number of connections between the cells.
3. the number of rows ny upon which the circuit should be placed.
4. the number of columns nx upon which the circuit should be placed.
In the following example, there are 3 cells, 3 connections between the cells,
and the circuit should be placed on a chip with two rows of two cells each.

The netlist file then contains one line per net.
Each net can connect to two or more logic blocks.
For each line, the first number is the number of logic blocks to which this net connects.
The remaining numbers are the block numbers connected to this net.
Note that blocks are numbered from 0.
So, in the following example, there are three nets:
1. one that connects blocks 0, 1 and 2,
2. one that connects block 2 to block 0,
3. one that connects block 1 to block 2.

**example netlist:**
```
3 3 2 2
3 0 1 2
2 2 0
2 1 2
```

**corresponding circuit:**
```
                .---.
            .-->| 1 |--.
            |   '---'  |
    .---.   |          |
.-->| 0 |---|          |
|   '---'   |          |
|           |          '-->.---.
|           |              | 2 |--.
|           '------------->'---'  |
|                                 |
'---------------------------------'
```

**target chip:**
```
 _________________
|                 |
|  .----. .----.  |
|  |Cell| |Cell|  |
|  |Site| |Site|  |
|  '----' '----'  |
|  .----. .----.  |
|  |Cell| |Cell|  |
|  |Site| |Site|  |
|  '----' '----'  |
|_________________|
```

