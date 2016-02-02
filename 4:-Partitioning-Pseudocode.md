Divide the cells arbitrary into two equal groups (or different by 1 at most)
Minimal crossing nets count = Current crossing nets count
Mark this initial solution as best solution

```
REPEAT algorithmPasses {
  REPEAT totalCellsCount {
    Unlock all cells
    FOREACH cell
      Calculated and update gain
    Move max gain cell to the another group and lock this cell
    IF (current crossing nets count <= minimal crossing nets count)
      Minimal crossing nets count = Current crossing nets count
      Mark this solution as best solution
  }
}
```

#### Basic K&L Gain Function: ####

For each cell, merely indicates the reduction of crossing nets if this cell is moved.
Instead of checking if a cell is locked or causing imbalance, this information is integrated into the gain function, namely, if the cell is locked or is causing imbalance, the gain of this cell is –infinity, hence will be never chosen.

**Notations:**
```
  crossingNets#             : current crossing nets count
  crossing#NetsIfMoved(cell): crossing nets count if 'cell' is moved
  isLocked(cell)            : indicates if 'cell' is locked
  movingCauseImbalance(cell): indicates if moving 'cell' causes imbalance

basicK&L(cell) = isLocked(cell) OR movingCauseImbalance(cell) ?
                 -INFINITY                                    :
                 crossingNets# - crossing#NetsIfMoved(cell)
```

#### Overbalanced K&L #1 Gain Function: ####

The basic K&L gain function is not good enough for hypergraph, since nets that do not affect the crossing count after moving a cell, will not affect the gain of that cell.
Actually, it is worth to move cell to other group with more cells connected to that cell, since several movements may cause to move all the cells to the other group, hence reducing crossing nets.
Equal gain cells should be overbalanced depends on the cell count at each group that are connected to each cell.
The ratio between cells count indicates how much it is worth to move a cell (calculated by ratio function bellow), the sign function indicates if the overbalance should be added or reduced from the gain.
Since small groups cause to reduce crossing nets count faster, alpha is intended to give higher overbalance to small groups.
The overbalance gain over the basic K&L function is between 0 and 1 (exclusive), hence will only overbalance equal gain cells.

**Notations:**
```
  cellsA#(cell): number of cells that are connected to 'cell'
                 and in the same group of 'cell'
  cellsB#(cell): number of cells that are connected to 'cell'
                 but in the other group of 'cell'
  RATIO(x,y)   : MIN(x,y)/MAX(x,y)
  SIGN(x)      : x=0 ? 0 : (x>0 ? 1 : -1)
  alpha        : a positive parameter, indicates the effect of the group size on the overbalance

  overbalanced1(cell) = BasicK&L + 0.5 + (   SIGN(cells#B-cells#A)
                                           * (cells#A+1)^(-alpha )
                                           * (1-RATIO(cells#B,cells#A))/2
                                          )
```

#### Overbalanced K&L #2 Gain Function: ####

This gain function is similar to the previous one, but each net is treated individually to overbalance equal gain cells.
The total overbalance sum is normalized to achieve overbalance smaller than 1.

**Notations:**
```
  cellsNetA#(cell,net): number of cells that are connected to 'cell'
                        through 'net' and in the same group of 'cell'
  cellsNetB#(cell,net): number of cells that are connected to 'cell'
                        through 'net' but in the other group of 'cell'
  totalCellsCount     : is the total cell count in the design. (or hypergraph vertices)

  overbalanced2(cell) =
          BasicK&L + 
          ( 0.5 + Sum over all nets, say 'net' that are connected to 'cell' {
                    (   SIGN(cellsNet#B-cellsNet#A)
                      * (cellsNet#A+1)^(-alpha )
                      * (1-RATIO(cellsNet#B,cellsNet#A))/2
                    )
                  }
          ) / totalCellsCount
```
