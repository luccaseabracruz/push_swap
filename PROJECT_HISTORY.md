# push_swap: Project History

> push_swap was developed between **26 May and 8 July 2025**, in 67 commits.
> Grade: **125/100** (mandatory + checker bonus + bonus efficiency), passed on
> the second attempt.
>
> It came after [libft](https://github.com/luccaseabracruz/libft),
> [ft_printf](https://github.com/luccaseabracruz/ft_printf) and
> [get_next_line](https://github.com/luccaseabracruz/get_next_line) in my 42
> Porto Common Core, and before [pipex](https://github.com/luccaseabracruz/pipex).

## The Story

push_swap is the first algorithm project of the Common Core. The subject gives
you two stacks, eleven operations and a list of numbers, and asks for the
shortest list of operations that sorts them. I did it under the older
curriculum, where it was an individual project. The program is not graded on
whether it sorts (that part is easy) but on **how few operations** it needs.
That turns a small C program into a real optimization problem, and I took it
very seriously. Probably too seriously, as it turned out.

### Foundations first, one pull request at a time

I didn't start with the algorithm. I started with the Makefile, then wrote the
operations one by one: `swap` on 28 May, `push` on 29 May, `rotate` and
`reverse_rotate` on 9 June. Each one had its own tests in a `tests.c` file
before I moved on.

I also used this project to practise a professional Git workflow. Every piece of
work lived on a feature branch (`makefile`, `basic-operations`, `parse-input`,
`turkish-sorting`, `handle-repetition`, `checker`, `lis-greedy`, `lis-logic`)
and was merged into `main` through a pull request, even though I was the only
person working on the repository.

### Choosing the algorithm

Before writing any sorting logic, I studied the options and talked with peers
who had already finished the project. The two common choices were **radix
sort** and the **Turk algorithm**.

Radix was the more attractive one as an engineer. It is a real algorithm with
uses outside this project, and it is simple and predictable. The Turk
algorithm, on the other hand, is made for push_swap: it only makes sense in
this two-stack, operation-counting world. But everyone I talked to agreed on one
thing: radix does not reach the efficiency needed for the bonus, and Turk does.

I wanted the bonus, so I went with Turk. Looking back, that was my first real
lesson in this project: the "better" algorithm depends on what you are
measuring.

### The cost struct

The heart of the Turk approach is deciding which number to move next. My answer
was to **simulate every possibility** before moving anything. For each number in
stack a, the program calculates how many rotations it would take to bring it to
the top of a, how many to prepare b to receive it, and which of the four ways of
combining those rotations is cheapest (merging them into `rr` or `rrr` when
both stacks turn the same way). The result is stored as a plan in a `t_moves`
struct. Only the cheapest plan is executed.

This took a few days to get right. The commit on 13 June is called "partial
logic with problems in `calc_moves`", and the branch that fixed it was named
`moves-big-struct`. On 16 June both `moves-big-struct` and `turkish-sorting`
were merged, and push_swap was sorting.

I also decided early to use **arrays instead of linked lists**. Most of my
colleagues used linked lists. I knew them well from libft, but here they felt
like overengineering. With an array, a number's index *is* its distance from the
top of the stack, which is exactly what the cost calculation needs. It also
meant one allocation per stack instead of one per number.

To see what the algorithm was really doing, I added
[o-reo's push_swap_visualizer](https://github.com/o-reo/push_swap_visualizer)
to the project. Watching the bars move made wasted rotations obvious in a way 
that a list of `ra` and `pb` never could.

### Hardening the input

A sorting program is only as good as its input handling. In June I added
detection of duplicate numbers (17 June) and protection against values outside
the `int` range. For that I replaced `ft_atoi` with an `ft_atol` that reads
into a `long`, so an overflow can be detected before the value is stored. Later
fixes handled an empty string `""` (25 June) and a bug where `0` as an input
was treated incorrectly (1 July). On 5 July all error messages were moved to
stderr, as the subject requires.

### The checker bonus

The bonus is a second program, `checker`, that reads operations from standard
input and says whether they sort the stack. My first attempt on 24 June was
committed as "begin logic with stdout reading problem". Reading the output of
one program as the input of another was new to me. My get_next_line solved it,
reading one instruction per line until the end of input.

Making the checker robust took several more days: fixing leaks in `ft_split`
(26 June), rejecting two instructions on the same line (27 June), and printing
`Error` for any unknown instruction (1 July). Along the way I also reorganized
the project twice. First I copied in only the libft functions push_swap
actually used, then on 30 June I moved them back into a proper `libft/` folder.

### Chasing efficiency

By the end of June, push_swap worked, and the Turk logic on its own was already
under the bonus thresholds. This is the part of the story where I should have
stopped, and didn't.

I wanted it to be *perfect*. On 3 July there are two commits called "learning
about the logic". I was studying the **Longest Increasing Subsequence**: the
idea that the numbers already in increasing order can stay in stack a while
everything else moves. On 4 July I merged a greedy version, with the honest
commit message "Not the best yet". On 7 July I replaced it with a proper
dynamic-programming version that builds a table of the longest subsequence
ending at each position and rebuilds the answer from it.

Understanding the LIS was rewarding, and adapting it to an algorithm that
already existed was a real challenge. But the results surprised me. The LIS
made some inputs better and others worse. When I measured it later, it saved
about 2% of operations on 100 numbers and cost slightly more on 500. I had
expected a clear win and got a trade-off.

That was the moment I understood something about algorithms that I now repeat
often: **there is no silver bullet**. Every technique is better in some
scenarios and worse in others, and the context decides. It was also the moment
I realized I had been running in circles. I had no clear goal for "good
enough", so every improvement only showed me the next one.

### The defense

My first evaluation failed. The algorithm was strong on 100 and 500 numbers,
but the evaluation sheet also checks **small inputs**: 1, 3 and 5 numbers have
their own targets (3 numbers in at most 3 operations, 5 numbers in at most 12).
The subject I had did not ask for that explicitly, so I had not optimized them.
The current version of the subject (10.2) now states these limits directly.

I don't think that was an accident. The evaluation sheet expects you to make
the program as good as you can, not just to do what is written. Real work
doesn't stop at the mandatory part either. The last algorithmic commit, on
8 July, turns the LIS off for inputs of five numbers or fewer. Those cases
are handled with a simple push-two, sort-three, push-back strategy that never
needs more than 11 operations.

The second evaluation passed with **125**: mandatory, the checker bonus and the
bonus efficiency targets.

### Looking back

push_swap is the project where I learned to **choose my battles**. I spent a
lot of time searching for a few operations less, and at some point I was no
longer making progress, just moving. Defining what "done" means before
starting, and moving on once you get there, is a skill. Learning it here cost
me some time but saved me much more in the projects that followed.

It was still one of the most rewarding projects of the Common Core. I broke my
head over different solutions, came up with the cost-simulation design, and
learned the theory behind the LIS. Finishing with a good result made all of
that worth it.

## How The Project Took Shape

1. **26 May 2025**: repository and Makefile (PR #14).
2. **28 May – 9 June**: the eleven operations: `swap`, `push`, `rotate` and
   `reverse_rotate`, each with tests (PR #15).
3. **11–12 June**: input parsing with error handling (PR #21).
4. **12–16 June**: the Turk algorithm with the `t_moves` cost struct,
   `sort_three` and `retrieve_numbers`; visualizer added (PRs #23, #24).
5. **17 June**: duplicate detection (PR #25) and `int` overflow protection with
   `ft_atol` (PR #29).
6. **24–27 June**: the checker bonus, with get_next_line, leak fixes and stricter
   instruction parsing (PR #31).
7. **30 June – 1 July**: libft moved into its own folder; protections in the
   operations, an `Error` for invalid checker instructions, and nothing printed
   for already-sorted input.
8. **3 July**: evaluation test scripts; studying the LIS.
9. **4 July**: greedy LIS (PR #32).
10. **5 July**: errors printed to stderr.
11. **7–8 July**: LIS by dynamic programming, Norm fixes, and the five-number
    optimization (PR #33).
