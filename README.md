# CSC-0101 homework

Parent homework repository for CSC-0101 Algorithms & Data Structures, Hult International Business School, Boston, Spring 2027. Professor Roger Hunt.

This repository is the public template students copy from. Homework itself is not submitted here. Each student keeps homework in their own private repository and invites Professor Roger Hunt as a collaborator.

Do not fork this repository. A fork of a public repository is public.

## Set up your private repository

1. On GitHub, create a new repository and set it to **Private**.
2. Copy the starter files from this parent repository into your private repository.

   In the browser: on this repository, click **Code**, then **Download ZIP**. Unzip it, then in your private repository use **Add file**, then **Upload files**.

   Or with git, after you have created the empty private repository:

   ```bash
   git clone https://github.com/rogerSuperBuilderAlpha/csc-0101-homework.git my-homework
   cd my-homework
   git remote remove origin
   git remote add origin https://github.com/<your-github-username>/<your-private-repo>.git
   git push -u origin main
   ```

3. Invite Professor Roger Hunt as a collaborator. His GitHub username is `rogerSuperBuilderAlpha`. In your private repository, open **Settings**, then **Collaborators**, then **Add people**, and enter that username. He has to accept the invitation before he can see the repository.

## How to submit

1. Put each take-home in `class-XX/` at the top of your private repository. Use two digits: `class-01`, `class-02`, and so on.
2. Copy the files in `templates/` into that class folder and fill them in.
3. Push the folder before the start of the class on that topic. Take-Home 1 is posted before Class 1 (Wednesday, January 20, 2027).

Each class folder holds the four parts of that take-home:

| File | What it is |
|---|---|
| `writeup.md` | A natural-language write-up of how you approach the problem. |
| `brute_force.py` | Your brute-force Python solution. |
| `optimized.py` | Your optimized Python solution. |
| `big_o.md` | Big-O time and Big-O space for both solutions. |
| `flowchart.md` | A mermaid flowchart of the brute-force solution, with failure points tagged F1, F2, F3. |

The paper handed out in class is the worksheet you work on. The submission is the class folder in your private repository.

## Running capstone: a pull request to pyphi

Starting in Class 1, open a pull request to the open-source pyphi repository, [wmayner/pyphi](https://github.com/wmayner/pyphi), and keep it going through the term.

Each time you submit a take-home, update `pyphi-status.md` in your private repository. State the current status of your pyphi pull request and include the link. Say whether it is not opened yet, opened, under review, changes requested, or merged, and what changed since your last take-home.

## Extra-credit capstone: a paper

Start writing a paper on any topic from the algorithmacy research repository, [algorithmacy-lab](https://github.com/rogerSuperBuilderAlpha/algorithmacy-lab). Prepare it for submission to an undergraduate conference, a journal, the [Algorithmacy conference](https://algorithmacy.org), or arXiv.

Put the draft in `extra-credit-paper/` in your private repository.

## Folder layout in your private repository

```
class-01/
  writeup.md
  brute_force.py
  optimized.py
  big_o.md
  flowchart.md
class-02/
  ...
pyphi-status.md
extra-credit-paper/
templates/
```

## Take-home problems

| Class | Date | Topic | Take-home |
|---|---|---|---|
| 1 | Wed Jan 20, 2027 | Big-O and Python memory | [#1672 Richest Customer Wealth](https://leetcode.com/problems/richest-customer-wealth/) |
| 2 | Mon Jan 25, 2027 | Arrays, strings and prefix sums | [#724 Find Pivot Index](https://leetcode.com/problems/find-pivot-index/) |
| 3 | Wed Jan 27, 2027 | Hash sets and hash maps | [#387 First Unique Character in a String](https://leetcode.com/problems/first-unique-character-in-a-string/) |
| 4 | Mon Feb 1, 2027 | Two pointers | [#344 Reverse String](https://leetcode.com/problems/reverse-string/) |
| 5 | Wed Feb 3, 2027 | Sliding window | [#1984 Minimum Difference Between Highest and Lowest of K Scores](https://leetcode.com/problems/minimum-difference-between-highest-and-lowest-of-k-scores/) |
| 6 | Mon Feb 8, 2027 | Stacks and queues | [#933 Number of Recent Calls](https://leetcode.com/problems/number-of-recent-calls/) |
| 7 | Wed Feb 10, 2027 | Monotonic stack and deque | [#503 Next Greater Element II](https://leetcode.com/problems/next-greater-element-ii/) |
| 8 | Mon Feb 15, 2027 | Linked lists | [#141 Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) |
| 9 | Wed Feb 17, 2027 | Recursion | [#231 Power of Two](https://leetcode.com/problems/power-of-two/) |
| 10 | Mon Feb 22, 2027 | Sorting | [#506 Relative Ranks](https://leetcode.com/problems/relative-ranks/) |
| 11 | Wed Feb 24, 2027 | Binary search | [#35 Search Insert Position](https://leetcode.com/problems/search-insert-position/) |
| 12 | Mon Mar 1, 2027 | Trees: traversal | [#226 Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) |
| 13 | Wed Mar 3, 2027 | Binary search trees | [#108 Convert Sorted Array to Binary Search Tree](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/) |
| 14 | Mon Mar 15, 2027 | Heaps and priority queues | [#1046 Last Stone Weight](https://leetcode.com/problems/last-stone-weight/) |
| 15 | Wed Mar 17, 2027 | Graphs and depth-first search | [#463 Island Perimeter](https://leetcode.com/problems/island-perimeter/) |
| 16 | Mon Mar 22, 2027 | Breadth-first search | [#542 01 Matrix](https://leetcode.com/problems/01-matrix/) |
| 17 | Wed Mar 24, 2027 | Topological sort | [#802 Find Eventual Safe States](https://leetcode.com/problems/find-eventual-safe-states/) |
| 18 | Mon Mar 29, 2027 | Shortest paths: Dijkstra | [#787 Cheapest Flights Within K Stops](https://leetcode.com/problems/cheapest-flights-within-k-stops/) |
| 19 | Wed Mar 31, 2027 | Union-find | [#990 Satisfiability of Equality Equations](https://leetcode.com/problems/satisfiability-of-equality-equations/) |
| 20 | Mon Apr 5, 2027 | Tries | [#648 Replace Words](https://leetcode.com/problems/replace-words/) |
| 21 | Wed Apr 7, 2027 | Backtracking | [#46 Permutations](https://leetcode.com/problems/permutations/) |
| 22 | Mon Apr 12, 2027 | Greedy algorithms | [#455 Assign Cookies](https://leetcode.com/problems/assign-cookies/) |
| 23 | Wed Apr 14, 2027 | Intervals and sweep line | [#57 Insert Interval](https://leetcode.com/problems/insert-interval/) |
| 24 | Wed Apr 21, 2027 | Dynamic programming: 1D | [#70 Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) |
| 25 | Mon Apr 26, 2027 | Dynamic programming: sequences and 2D | [#62 Unique Paths](https://leetcode.com/problems/unique-paths/) |
| 26 | Wed Apr 28, 2027 | Capstone: choosing the pattern | [#42 Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) |

There is no class during reading week (March 8 to 12) or on Patriots' Day (Monday, April 19).
