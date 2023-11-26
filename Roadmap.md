1. Implement an exhaustive search SAT solver, for reference.
   * Target: 16 October [done on schedule].
2. Implement a fuzz testing for SAT, independent on the solver used. It will validate success results.
   * Target: 17 October [done on schedule]
3. Implement a simple CDCL SAT solver, use the fuzz-testing from above to test it. Compare failure with exhaustive SAT failure.
   * Target: 24 October [done on schedule]
4. Implement DIMACS parser and integrate it with the SAT solvers.
   * Target: 26 October [done one day late]
5. Extend the SAT solver to support Boolean-SAT but with non-binary domains.
   1. The solver proper.
      * Target: 29 October [done late]
   2. Fuzzing for the solver, for the satisfied solutions.
   3. Fuzzing for the unsatisfied solutions (requires converting signed-CNF to Bool-SAT and making sure that the Bool-SAT also fails).
6. Extend the SAT solver to support Many-Valued SAT.
7. Write a global solver, that can host many smaller solvers.
   1. Solvers working on the same domain type.
   2. Solvers that can work on multiple domain types.
   3. Write a sync-solver that connects between different domain types.

   
 