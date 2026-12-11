*This project has been created as part of the 42 curriculum by lseabra-*

# push_swap

<p align="center">
  <img src="assets/push_swap_visualizer.gif" alt="push_swap sorting 100 random numbers, shown in o-reo's push_swap_visualizer" width="720">
  <br>
  <sub>GIF source: <a href="https://medium.com/@ayogun/push-swap-c1f5d2d41e97">Push_Swap</a> by @ayogun on Medium.</sub>
</p>

## Description

**push_swap** is a program that sorts a list of integers using **two stacks and
a limited set of predefined moves** (swap, push, rotate and reverse rotate). It
prints the moves it used, and it must use as few moves as possible. Sorting is
the easy part. The challenge is the move count: the program is graded on how
few operations it needs for 100 and 500 random numbers.

My strategy, in one sentence: for every number in stack a, count how many moves
it would take to put it in the right spot in stack b (rotate a until the
number is on top, and rotate b so the number lands just above the biggest number
that is smaller than it), then push the cheapest one, and repeat.

The bonus is **checker**, a second program that reads a list of operations from
standard input, applies them to the stacks and answers `OK` if the result is
sorted or `KO` if it is not.

| | |
|---|---|
| **Developed** | 26 May – 8 July 2025 (67 commits, 11 merged pull requests) |
| **Grade** | 125/100 (mandatory + checker bonus + bonus efficiency), second attempt |
| **Algorithm** | Turk-style greedy insertion with cost simulation, plus a Longest Increasing Subsequence filter |
| **Results** | 100 numbers: 550 operations on average · 500 numbers: 5119 on average |

### Key Concepts

- **Algorithm design under a cost model**: what counts is the number of
  operations, not CPU time.
- **Greedy strategies**: simulating every candidate move and always taking the
  cheapest one.
- **Dynamic programming**: Longest Increasing Subsequence (LIS) by tabulation,
  with path reconstruction.
- **Choosing data structures**: arrays instead of linked lists, and why.
- **Defensive input parsing**: integer overflow, duplicates, malformed numbers,
  quoted arguments.
- **Memory management**: every allocation freed on every exit path.

## The rules

There are two stacks, **a** and **b**. All the numbers start in **a**, the first
argument at the top. The goal is to finish with every number back in **a**,
sorted in ascending order (smallest on top), and **b** empty.

| Operation | Effect |
|---|---|
| `sa` / `sb` / `ss` | Swap the first two elements of a / b / both |
| `pa` / `pb` | Take the top of b and put it on a / take the top of a and put it on b |
| `ra` / `rb` / `rr` | Rotate up: the first element becomes the last (a / b / both) |
| `rra` / `rrb` / `rrr` | Rotate down: the last element becomes the first (a / b / both) |

### Efficiency targets, and why the bonus is harder

The output is checked against a maximum number of operations. If the list is
longer, or the numbers don't end up sorted, the grade is 0.

| Input | Target |
|---|---|
| 3 numbers | at most 3 operations |
| 5 numbers | at most 12 operations |
| 100 numbers | fewer than 700 operations for 100% (minimum validation from under 1,100 to 1,300, depending on the 500 result) |
| 500 numbers | no more than 5,500 operations for 100% (minimum validation from under 5,500 to 11,500, depending on the 100 result) |

A program can pass with a lower grade using looser combinations, such as 100
numbers under 1,100 and 500 under 8,500. **The bonus is much more demanding**:
it is only evaluated if the mandatory part is perfect, which means every
benchmark at the highest tier (under 700 and at most 5,500). A checker alone is
not enough; the algorithm has to be efficient too.

> These targets come from the current subject (version 10.2). In the older
> version I did, the 3- and 5-number limits were not written in the subject.
> They were only on the evaluation sheet.

## How I solved it

### Choosing an algorithm: Turk or radix?

The two most common approaches at 42 are **radix sort** and the **Turk
algorithm**. I studied both and talked with peers before writing any logic.

- **Radix sort** replaces each number with its rank (0 to n−1) and sorts bit by
  bit: for each bit, numbers with a 0 go to b and numbers with a 1 rotate in a,
  then everything comes back. It is simple, predictable and a real algorithm
  you can use outside this project. But it needs roughly 1,100 operations for
  100 numbers and 6,800 for 500, which is far above the limits for full marks.
- **The Turk algorithm** is designed for push_swap itself. It moves numbers to b
  one at a time, always choosing the number that is cheapest to place, so that
  b stays sorted. It is less general, but it reaches the bonus thresholds.

I wanted the bonus, so I chose the Turk approach. There is no universally best
algorithm, only the best one for a given context, and here the context was a
cost model that counts operations.

### Why arrays, not linked lists

Most push_swap implementations use linked lists. I used plain arrays:

```c
typedef struct s_stack
{
	int		*arr;
	int		len;
}			t_stack;
```

I know linked lists well, but here they felt like overengineering:

- **The index is the cost.** A number at index `pos` needs `pos` rotations
  (`ra`) to reach the top, or `len - pos` reverse rotations (`rra`). The whole
  cost calculation below is built on that.
- **One allocation per stack.** Both stacks are allocated once, with room for
  every number. There is no `malloc`/`free` per node, so there is much less to
  leak.
- **The LIS works directly on the array**, by index.

The trade-off: `rotate` and `push` shift every element of the array, so each
operation is O(n), where a linked list could relink a few pointers in O(1). With
at most 500 numbers that cost is negligible, and the grade counts operations,
not CPU time. I chose the simpler structure.

### The core idea: simulate every move, keep the cheapest plan

The idea is simple, even if it takes a moment to picture. Numbers move from a
to b one at a time, and b is kept sorted from biggest to smallest. To push a
number from a into the right spot in b, two things must happen first:

- **rotate a** until the number is on top, so it can be pushed;
- **rotate b** until the biggest number that is smaller than it is on top, so the
  new number lands right above it. (If b has no smaller number, the new number
  is the smallest and goes above b's biggest.)

The **cost** of a number is how many moves those two rotations take. On every
turn the program calculates that cost for **every** number in a, and pushes the
cheapest one.

**Example.** a is `7 3 9 5` and b is `8 6 2` (tops on the left). To push `5`:

- In a, `5` is 3 positions from the top: 3 × `ra`, or just 1 × `rra`.
- In b, it must land above `2`, which is 2 positions down: 2 × `rb`, or
  1 × `rrb`.
- Both stacks can turn down at the same time with a single `rrr`. Cost:
  **1 move**, then `pb`. b becomes `5 2 8 6`, still in order when you read it in
  a circle (8, 6, 5, 2).

In detail:

1. **Cost in a.** The number at position `pos` needs `ra = pos` operations going
   up, or `rra = len - pos` going down.
2. **Target in b.** `find_best_pos` finds the largest number in b that is still
   smaller than the candidate, as described above.
3. **Four strategies.** Both stacks have to rotate, and each can go either way.
   `opt_moves` compares the four combinations. When both stacks turn the same
   way, the rotations are merged into `rr` or `rrr`, so the cost is the larger
   of the two numbers, not their sum.

   | Strategy | Cost |
   |---|---|
   | `ra` + `rb` (shared as `rr`) | max(ra, rb) |
   | `rra` + `rrb` (shared as `rrr`) | max(rra, rrb) |
   | `ra` + `rrb` | ra + rrb |
   | `rra` + `rb` | rra + rb |

4. **The plan is a struct.** The best strategy for a candidate is stored as a
   plan:

   ```c
   typedef struct moves
   {
   	int		ra;
   	int		rb;
   	int		rra;
   	int		rrb;
   	bool	rev_a;   /* a turns down (rra) instead of up (ra) */
   	bool	rev_b;   /* b turns down (rrb) instead of up (rb) */
   	int		total;   /* operations this plan costs */
   }			t_moves;
   ```

   `find_cheapest` builds a plan for every candidate and keeps the one with the
   lowest `total`. Only then does `exec_moves` run it: first the shared `rr` or
   `rrr`, then the remaining single rotations, then `pb`.

Simulating and executing are completely separate steps. Nothing is moved until
the cheapest plan is known. This is my design of the Turk cost step, and the
part of the project I am most proud of.

### The LIS filter: numbers that never need to move

A **Longest Increasing Subsequence** is the longest set of numbers that already
appear in increasing order, though not necessarily next to each other. In
`5 1 4 2 3`, the LIS is `1 2 3`. Those numbers are already in the right order
relative to each other, so they can stay in a while everything else moves to b.

`lis_utils.c` computes it with **dynamic programming by tabulation**, in O(n²):

```c
/* dp[i]   = length of the longest increasing subsequence ending at i
   prev[i] = index of the previous element in that subsequence */
if (a->arr[j] < a->arr[i] && lis->dp[j] + 1 > lis->dp[i])
{
	lis->dp[i] = lis->dp[j] + 1;
	lis->prev[i] = j;
}
```

Following `prev[]` back from the index with the largest `dp` rebuilds the
subsequence. My first version (4 July) was greedy and did not always find the
longest one. The tabulation version replaced it three days later.

**What the LIS actually changed.** I expected a clear improvement. I measured
my final program against the same program with the LIS filter turned off, on
the same random inputs:

| Input | With LIS | Without LIS | LIS better / worse |
|---|---|---|---|
| 100 numbers (200 runs) | 550.0 avg, 607 max | 561.7 avg, 630 max | better in 123, worse in 73 |
| 500 numbers (60 runs) | 5118.9 avg, 5419 max | 5091.3 avg, 5363 max | better in 24, worse in 36 |

About 2% better for 100 numbers, and slightly *worse* for 500. Leaving more
numbers in a makes some insertions cheaper and others more expensive. The LIS
was worth it for what I learned, and it is another example of the same lesson:
in algorithms there is no silver bullet.

### Putting it together

1. **Parse and validate** the input (next section). If it is already sorted,
   print nothing.
2. **2 or 3 numbers**: solved directly. `sort_three` needs at most 2 operations.
3. **More than 5 numbers**: compute the LIS. Its members stay in a.
4. Push the first two numbers that are not in the LIS to b (`ra` past the ones
   that are).
5. **Loop**: simulate every remaining candidate, execute the cheapest plan,
   `pb`. Stop when a only holds the LIS (or 3 numbers).
6. If 3 numbers remain in a, `sort_three`.
7. **Push everything back**: for each number on top of b, `retrieve_numbers`
   rotates a by the shortest path to the right slot (just before the next
   larger number) and runs `pa`.
8. **Finish** by rotating the smallest number to the top.

For 4 and 5 numbers the LIS is skipped, so two numbers go to b, `sort_three`
sorts the rest, and they come back. That gives at most 11 operations for 5
numbers, below the limit of 12.

### Input validation

The input is validated completely **before any move is printed**. A single bad
value means the whole input is rejected, so the program never prints half a
solution for data it doesn't trust.

**What is accepted.** Numbers can be given as separate arguments, in a single
quoted string separated by spaces, or both: `./push_swap 3 2 1`,
`./push_swap "3 2 1"` and `./push_swap "3 2" 1` are the same. Each argument is
split on spaces with `ft_split`, and every piece must be an integer, with an
optional `+` or `-` sign (`+5`, `-3` and `007` are valid).

**What is an error.** `Error` is printed to **stderr** and the program exits
with status 1 when there is:

- something that is not an integer: `1 a`, `+`, `-`, or a tab instead of a space
- an empty argument: `""`
- a value outside the `int` range. Each number is read with `ft_atol` into a
  `long`, so `2147483648` can be detected as too big *before* it is stored in
  an `int`, where it would silently overflow.
- a duplicate, including `0 -0`, which are the same number

Validation happens in `parse_input` and `validate_num` (`input_utils.c`). Both
stacks are allocated before parsing, and on any error everything is freed
before exiting.

**What "no numbers" means.** If you give no arguments, or arguments that
contain only spaces, no numbers were passed. My reasoning at the time was
simple: the program's job is to sort all the numbers it received, and it
received none. Zero numbers are already sorted, so push_swap prints nothing and
exits with 0, and checker answers `OK`. It is a debatable interpretation and
not the only valid one, but it was a deliberate choice.

### Bonus: checker

`checker` takes the same arguments, then reads operations from stdin one line
at a time with my **get_next_line**. It applies each one to its own stacks and
prints `OK` if a is sorted and b is empty, or `KO` otherwise. An unknown
instruction prints `Error`. It reuses the same operation functions as push_swap,
in a version that does not print anything.

## Instructions

### Compilation

```bash
make          # builds push_swap (and libft first)
make bonus    # builds checker
make clean    # removes build/
make fclean   # also removes the binaries and archives
make re       # rebuild from scratch
```

All sources compile with `-Wall -Wextra -Werror`. Object files go to `build/`,
and running `make` or `make bonus` a second time does not relink (the bonus
uses a `.bonus` marker file).

### Usage

```bash
$ ./push_swap 2 1 3 6 5 8
ra
pb
ra
ra
pb
rra
pa
rra
rra
pa

$ ./push_swap 3 2 1
ra
sa

$ ARG="4 67 3 87 23"; ./push_swap $ARG | ./checker $ARG
OK

$ ARG="4 67 3 87 23"; ./push_swap $ARG | wc -l   # count the operations
```

### Testing

- `checker_linux` is the reference checker provided by 42. It is used the same
  way as my `checker`.
- `make -C tests` builds both programs and runs my test scripts: already-sorted
  inputs, 5 random numbers (< 12 operations), 100 random numbers (< 700) and 500
  random numbers (< 5500). Each run is validated by `checker_linux`.
- `push_swap_test_linux.sh` is a community tester (by gemartin) that also
  covers error handling and leaks.
- I used [o-reo's push_swap_visualizer](https://github.com/o-reo/push_swap_visualizer)
  to watch the algorithm run and spot wasted moves.

## What I learned

- **There is no silver bullet in algorithms.** Radix is more reusable, Turk
  scores better here, and the LIS helped on 100 numbers but not on 500. The
  right choice depends on the context.
- **Separating simulation from execution** makes greedy algorithms easy to
  reason about: compute the plan, compare plans, then run the winner.
- **Choose the simplest data structure that fits.** Arrays made the cost model
  trivial to compute.
- **Dynamic programming in practice**: building a table, and rebuilding the
  answer from it.
- **Special cases matter.** I failed my first evaluation because 3- and
  5-number inputs were not as efficient as they should be. The evaluation sheet
  asked for that, even though the subject did not mention it.
- **Know when to stop.** I spent a long time chasing a few operations less
  without a clear target. Setting a goal and moving on once it is reached is a
  skill too.

## History

I built push_swap between May and July 2025. I wrote the operations first, each
with its own tests, and worked in feature branches merged through pull requests.
Next came input parsing, then the Turk algorithm with the cost struct in June,
the checker bonus, and finally the LIS experiments in July. The first
evaluation failed on small inputs. After optimizing the special cases, the
second one passed with 125.

The full story is in [PROJECT_HISTORY.md](PROJECT_HISTORY.md).

## Resources

### References

- [Push Swap — A journey to find most efficient sorting algorithm](https://medium.com/@ayogun/push-swap-c1f5d2d41e97)
- [o-reo/push_swap_visualizer](https://github.com/o-reo/push_swap_visualizer):
  the visualizer I used during development
- [Longest increasing subsequence](https://en.wikipedia.org/wiki/Longest_increasing_subsequence)
  (Wikipedia), for the O(n²) dynamic programming approach
- [Radix sort](https://en.wikipedia.org/wiki/Radix_sort) (Wikipedia), the
  alternative I compared against

### AI Usage

All the code was written by me, without AI. The documentation (this README and
`PROJECT_HISTORY.md`) was written by Claude (Anthropic), based on an interview
with me and on the project's commit history, and reviewed by me.


## Need help?

If you're a student working on this project and you're stuck, or you just want
to talk it through, I'm happy to help you understand the theme. You can find me
as **lseabra-** on the 42 intra and Slack, on
[LinkedIn](https://www.linkedin.com/in/luccaseabracruz/), or by email at <lucca1609.ls@gmail.com>.
