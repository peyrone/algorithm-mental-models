## 2026-12-05

### Learning Activities

- Solved 14 Easy LeetCode problems using Python.
- Practiced Binary Search, Dynamic Programming, Backward Traversal, and Carry Propagation.
- Optimized DP space complexity from O(n) to O(1).
- Documented algorithm patterns and mental models.

### Key Learnings

- Binary Search: First True, Boundary Search, and Loop Invariant.
- Dynamic Programming: State, Base Cases, State Transition, and Space Optimization.

### Areas for Improvement

- Improve pattern recognition and algorithmic reasoning.
- Identify State Transitions independently.
- Reduce dependency on hints and memorized solutions.

### Next Steps

- Revisit solved problems without looking at previous solutions.
- Apply mental models to new problems.

## 2026-12-06

### Learning Activities

- Solved 0001 Two Sum using Brute Force pairwise comparison.
- Solved 0009 Palindrome Number by reversing half of the number without string conversion.
- Solved 0013 Roman to Integer using a Hash Map and Backward Traversal (refined on 2026-12-07).
- 0009 reflection records a reviewed solution; independence is not recorded for 0001 and 0013.

### Key Learnings

- Stopping vs. Success Conditions: the loop stops when the reversed half reaches the remaining half; success must cover both even and odd lengths.
- Boundary Conditions: reject negative numbers and trailing zeros before iteration.
- Replace enumerated special cases with a general rule: subtract when a smaller value precedes a larger one.

### Areas for Improvement

- Overlooked the middle digit in odd-length numbers (0009).
- Incorrect boundary handling and overgeneralized conditions (0013).
- 0001 remains O(n²); the bottleneck is identified but not yet resolved.

### Next Steps

- Re-solve 0009 independently without reviewing the solution.
- Reduce 0001 to O(n) by removing repeated pair comparisons.

## 2026-12-07

### Learning Activities

- Solved 0014 Longest Common Prefix using Horizontal Scanning.
- Solved 0020 Valid Parentheses using a Stack and Hash Map.
- Solved 0021 Merge Two Sorted Lists using a Dummy Node and Two Pointers.
- Solved 0026 Remove Duplicates from Sorted Array and 0027 Remove Element using read/write Two Pointers.
- Solved 0028 Find the Index of the First Occurrence using Brute Force matching with pointer reset.
- Independence is not recorded in the notebooks.

### Key Learnings

- Loop Invariants: the common prefix only shrinks (0014); the Stack holds only unmatched opening brackets (0020); the first k positions hold valid elements (0026, 0027).
- The read/write pointer pattern transfers directly between in-place filtering problems.
- A Dummy Node removes the head special case; the remaining sorted list can be attached directly.
- Terminate early at the first mismatch or invalid bracket.

### Areas for Improvement

- Continued scanning after a mismatch and mishandled boundaries (0014).
- Incorrect control flow and missing empty-Stack validation (0020).
- 0028 keeps a redundant start_index and repeats comparisons after a mismatch.

### Next Steps

- Remove start_index in 0028 by deriving the start position from the two pointers.
- State the Loop Invariant before implementing each loop.

## 2026-12-10

### Learning Activities

- Solved 0035 Search Insert Position using Binary Search (Lower Bound) on a half-open interval [left, right).
- Solved 0069 Sqrt(x) using Binary Search to locate the first invalid value.
- Solved 0058 Length of Last Word using Reverse Traversal.
- Solved 0066 Plus One using Reverse Traversal and Carry Propagation.
- Solved 0070 Climbing Stairs using Dynamic Programming with O(1) space.
- Solved 0083 Remove Duplicates from Sorted List using in-place reference modification.
- Independence is not recorded in the notebooks.

### Key Learnings

- Binary Search: define the interval and predicate first; return the converged boundary, not the last mid.
- Last valid value = first invalid value − 1 (0069).
- State Transition: ways(n) = ways(n − 1) + ways(n − 2); only the previous two states are required.
- Carry Propagation stops once the carry is absorbed; the all-9 case is resolved after the loop because loop termination already carries that information.
- Pointer reassignment differs from reference modification; keep the current pointer in place after a deletion to handle consecutive duplicates.

### Areas for Improvement

- Incorrect comparison condition and return value in 0069: the search boundary was not defined before coding.
- Missing Boundary Conditions in backward traversal, causing unintended negative indexing (0058).
- Moved the pointer instead of modifying the node reference (0083).
- 0058 Mental Model still describes two pointers while the solution uses one pointer and a counter.

### Next Steps

- Practice first-valid and last-valid Binary Search boundary problems.
- Identify State Transitions independently in new Dynamic Programming problems.
- Apply reference modification to other linked list problems.

## 2026-12-12

### Learning Activities

- Solved 0088 Merge Sorted Array using reverse Two Pointers and in-place writes.
- Independence is not recorded in the notebook.

### Key Learnings

- Writing from the end of nums1 prevents overwriting unprocessed elements.
- Only leftover nums2 elements need copying; leftover nums1 elements are already in their final positions.
- Same merge logic as 0021, adapted to arrays by reversing direction.

### Areas for Improvement

- The reflection repeats the Mental Model; complexity, mistakes, and status are not recorded.

### Next Steps

- Complete the 0088 reflection, including the Loop Invariant: all positions after k are final.

## 2026-12-13

### Learning Activities

- Solved 0094 Binary Tree Inorder Traversal using recursive DFS.
- Solved 0100 Same Tree and 0101 Symmetric Tree using recursive pairwise comparison.
- Solved 0104 Maximum Depth of Binary Tree using bottom-up recursion.
- Solved 0108 Convert Sorted Array to BST using Divide and Conquer.
- Independence is not recorded; 0108 reflection references an initial solution that was revised.

### Key Learnings

- Recursive Decomposition: define base cases first (both None, one None, value mismatch), then define how subproblem results combine.
- Mirror comparison pairs outer subtrees (p.left, q.right) and inner subtrees (p.right, q.left).
- Bottom-up computation: depth = 1 + max(left depth, right depth).
- Selecting the middle element as the root preserves BST ordering and height balance.
- The implicit call stack preserves traversal state that is otherwise lost when moving to child nodes.

### Areas for Improvement

- Incorrect base case ordering and unsafe node access (0100); compared corresponding instead of mirrored subtrees (0101).
- Applied Binary Search logic to 0108 and discarded unprocessed elements; Divide and Conquer must process both halves.
- Documented improvements are not reflected in the code: 0100 and 0101 evaluate both subtrees before combining; 0104 still adds 1 in both branches; 0108 still uses array slicing; 0094 lists Iterative DFS, but only the recursive version is present.
- Complexity analysis omits hidden costs: list concatenation in 0094 and slicing in 0108 make the stated O(n) bounds inaccurate.
- Recurring since 2026-12-06: Boundary Condition errors (0009, 0013, 0014, 0020, 0058, 0069) and improvements identified in reflections without follow-up (0001, 0028).

### Next Steps

- Apply short-circuit evaluation in 0100 and 0101, index boundaries in 0108, and an explicit Stack in 0094.
- Recalculate time and space complexity, including slicing and concatenation costs.
- Practice Preorder and Postorder Traversal, Minimum Depth of Binary Tree, and Balanced Binary Tree.
- Re-solve 0001 and 0009 independently.

## 2026-12-21 - 2026-12-22

### Learning Activities

- Recalled the solutions to the Easy problems, 0001 to 0108, without reviewing the notebooks.
- Continued studying Medium problems 0002, 0003, and 0102, but still had difficulty solving them independently.
- Read about learners who struggled before succeeding, such as Barbara Oakley. Difficulty does not mean a lack of ability to learn; it means building mental models, restructuring how to learn, and adapting to improve learning skills.

## 2026-12-22

### Learning Activities

- Solved 0005 Longest Palindromic Substring using Expand Around Center, but still had difficulty solving it independently.
- Understood the manual process: pick each center (one character for odd lengths, two characters for even lengths), then expand left and right while the characters match.
- Could not translate that process into code without AI help.

## 2026-12-23

### Learning Activities

- Solved 0006 Zigzag Conversion using a single pointer and a direction variable to track the current row and movement direction without using 2D arrays.
- Understood the manual process: write characters in a zigzag pattern, then read row by row.
- Still in the process of learning: combining memorization with building the mental model, because I had never solved this problem before and did not know how to initialize the solution.

## 2026-12-24

### Learning Activities

- Solved 0007 Reverse Integer using a single pointer, checking whether the next digit could cause overflow before adding it to the result.
- Understood the manual process: reverse the digits of the integer, then check for overflow and return 0 if it occurs.
- This solution is similar to 0009 Palindrome Number but adds overflow checks, an approach I can apply to other problems that involve reversing numbers.