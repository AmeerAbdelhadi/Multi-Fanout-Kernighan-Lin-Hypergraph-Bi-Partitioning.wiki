```
  partitioning INFILE [OPTIONS]
```

**Options:**
```
  -help       (or -h): Print this message
  -gui        (or -g): Enable graphical user interface (GUI) 
                       Automatically enabled if postscript is enabled
  -verbose    (or -v): Enable verbose logging,
                       Automatically enabled if GUI is disabled
  -postscript (or -p): Generate PostScript every screen refresh
                       Will enable GUI mode
  -runmode    (or -r): Run mode, followed by one of the following
                       'step'  (or 's'): display results every one step
                       'pass'  (or 'p'): display results every full pass
                       'final' (or 'f'): display print final result only
                       Default mode is 'step'
  -iterations (or -i): Number of K&L algorithms iterations/passes
                       * Followed by an integer, determines exact number of
                         algorithm passes
                       * Followed by an m<integer> (e.g. m3), determines the
                         number of max ineffective passes before termination
                       Default is m3 (run until 3 passes show no improvements
  -function   (or -f): Gain function, one of: 0, 1, or 2, as follows:
                       0: Original K&L gain func (reduction in crossing nets)
                       1: Outbalanced K&L 1, equal gain cells are outbalanced
                          by the ratio of cell amount in each group among all
                          the cells which are connected to each specific cell
                       2: Outbalanced K&L 2, equal gain cells are outbalanced
                          by the ratio of cell amount in each group among all
                          the cells which are connected to each specific cell
                          ,calculated for each net individually, & normalized
                       Default is 2 (Outbalanced K&L 2)
  -alpha      (or -a): a float positive parameter, used to increase the gain
                       of the small groups in order to converge fater
                       Default is 1
```

**Input file syntax:**
```
  <CELLS#> <NET#> <ROWS#> <COLUMNS#>
  <#CELLS_CONNECTED_TO_NET_1> <LIST_OF_CELLS_CONNECTED_TO_NET_1>
  <#CELLS_CONNECTED_TO_NET_2> <LIST_OF_CELLS_CONNECTED_TO_NET_2>
  ...
  <#CELLS_CONNECTED_TO_NET_n> <LIST_OF_CELLS_CONNECTED_TO_NET_n>
```

**Examples:**
```
  partitioning cps.txt (using default options)
  partitioning cps.txt -gui -iterations 10 (GUI enabled, run 10 passes)
  partitioning cps.txt -gui -iterations m3 (stop after 3 ineffective passes)
  partitioning cps.txt -gui -iterations m3 -runmode pass (draw every pass))
  partitioning cps.txt -gui -verbose -postscr -runmode pass -iter m4 -func 0
  partitioning cps.txt -g -v -p -r p -i m4 -f 0 (same as above)
```

#### Run test cases in batch mode: ####
To run several test cases in batch with variant parameters, use ’runall.csh’ C-Shell script:
```
runall.csh <path to input files>
```
e.g.
```
runall.csh infiles/
```

The script runs partitioning for all test cases in verbose mode and default parameters, with all possible combinations of gain functions and alphas.
The output is logged into ‘out’ directory for every run separately.
Minimal crossing nets results are listed in ’results.nets’, and minimum passes required for convergence are listed in ’results.pass’, for each test case and parameter combination.

