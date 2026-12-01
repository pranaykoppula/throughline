# How was I supposed to think of that?

Last reviewed: 2026-12-01

A guide page, not a concept page: no story of its own. It's for the moment everyone knows, looking at a clever solution and wondering how anyone came up with it. [Choosing a data structure](choosing.md) says which structure answers which question; this page is about seeing which question a problem is asking when nobody tells you.

## The honest answer

Mostly, you weren't supposed to invent it. A stack of bars still waiting for their right edge, a binary search over possible answers, a table of smaller answers filled in order: each took someone real time to find the first time, and each is taught now because it keeps working. What experienced people have isn't a faster way of inventing. It's a bigger collection of shapes, each filed under the clue that should bring it to mind.

That's learnable, and three habits do most of the work. Let the size of the input tell you how fast the answer has to be. Write the slow answer and find what it wastes. And file every problem you solve under its clue, not its name. When real invention does happen, it usually looks like the stories in this wiki: a slow answer that works, improved one step at a time once someone sees where it's wasteful.

## 1. Let the size set the target

The limits on the input are a message from whoever set the problem. A computer does very roughly a hundred million simple steps a second, so the largest input says how the work is allowed to grow ([growth](growth.md)).

| If the input is up to about | The work can grow like | Which usually means |
| --- | --- | --- |
| 10 | *n*! | Try every order |
| 20 | 2<sup>*n*</sup> | Try every subset, or use subsets as the states of a table |
| 500 | *n*³ | Three nested loops; a table over every stretch of the input |
| 5,000 | *n*² | Every pair; a table over two strings |
| 1,000,000 | *n* log *n* or *n* | Sort once, keep a heap, or make one pass with a stack, a window or a hash table |
| A billion, as a value rather than a count | log of the value | Halve over the values: binary search on the answer |

The boundaries are blurred on purpose, and the size is a hint, not a proof. Sometimes the slow answer fits: in [splitting the translation](../exercises/dsa/split-array-largest-sum.md) the table that takes *n*² × *k* steps passes, and the faster idea is a bonus.

## 2. Write the slow answer, then find the waste

The fast answer is almost always the slow answer with its waste taken out. So write the slow one first, in words if not in code, and run it on a small example. Ask what it does more than once, and what it looks at that can't possibly matter. The answer usually names the structure.

| The slow answer keeps… | Instead… | Which is | For example |
| --- | --- | --- | --- |
| Solving the same smaller question again | Solve each once and write it down | [Dynamic programming](dynamic-programming.md) | [The last balloon](../exercises/dsa/burst-balloons.md), [the marker in the sequence](../exercises/dsa/distinct-subsequences.md) |
| Rescanning a window that only moved one step | Keep a summary of the window, and update it at both ends | A sliding window, often over a [queue](queues.md) | [The shortest crash signature](../exercises/dsa/minimum-window-substring.md), [the busiest five minutes](../exercises/dsa/sliding-window-maximum.md) |
| Looking back, for each item, for the nearest one that's smaller or larger | Keep only the items that could still be the answer, in order | A stack of candidates ([power and predictability](power-and-predictability.md)) | [The biggest banner](../exercises/dsa/largest-rectangle-in-histogram.md), [the formula box](../exercises/dsa/basic-calculator.md) |
| Trying every possible answer | If "is *x* enough?" flips from no to yes only once, halve over *x* | Binary search on the answer ([divide and conquer](divide-and-conquer.md)) | [Splitting the translation](../exercises/dsa/split-array-largest-sum.md), [the rescue boat's first chance](../exercises/dsa/swim-in-rising-water.md) |
| Finding the best again after every change | Keep the best on top | A [heap](heaps.md) | [The waiting-room screen](../exercises/dsa/find-median-from-data-stream.md), [the city's outline](../exercises/dsa/the-skyline-problem.md) |
| Comparing each item with every later one | Sort, and count while merging the halves | Split, solve, combine ([sorting](sorting.md)) | [The readings that came after](../exercises/dsa/count-of-smaller-numbers-after-self.md), [the price that more than halved](../exercises/dsa/reverse-pairs.md) |
| Matching each word separately against the same text | Share the beginnings the words have in common | A [trie](tries.md) | [The letter grid](../exercises/dsa/word-search-ii.md), [the shop's search box](../exercises/dsa/prefix-and-suffix-search.md) |
| Searching for where something is, or whether it's there | Put it where its key says | [Hashing](hashing.md), sometimes using the input itself as the table | [The first free locker](../exercises/dsa/first-missing-positive.md) |
| Trying every order of choices | Find the rule that's never wrong to apply first | A [greedy algorithm](greedy.md), with a reason it's safe | [The stickers on the chart](../exercises/dsa/candy.md), [the training year](../exercises/dsa/course-schedule-iii.md) |
| Removing each link and checking what's still connected | One walk that remembers when each place was first reached | A depth-first search over the [graph](graphs.md) | [The cable you can't lose](../exercises/dsa/critical-connections-in-a-network.md) |
| Trying to parse by trial and error | Name every state the reader can be in | A [state machine](state-machines.md) | [The price column](../exercises/dsa/valid-number.md) |
| Using one structure for several questions, so one of them is slow | One structure per question, kept in step | A hash table joined to a list ([choosing](choosing.md)) | [The least-asked question](../exercises/dsa/lfu-cache.md), [the leaderboard's ends](../exercises/dsa/all-oone-data-structure.md) |

## 3. Ask what you'd need to know

Look at the slowest step of the slow answer and ask: what would I need to know already, to do this step at once? Then ask what it would cost to keep that knowledge up to date as you go. The data structure is whatever keeps it up to date cheaply.

For the biggest rectangle in a histogram, the slow step is walking left from each bar to find the first shorter one. To skip the walk you'd need to know, at every moment, which earlier bars could still be someone's first shorter bar. Those are the bars with nothing shorter after them, an increasing run, and keeping an increasing run as new bars arrive is a stack. For the median of a stream, you'd need to know the middle; keeping the middle as numbers arrive is two heaps, one either side of it.

## 4. Do a small one by hand

Work a small example on paper, slowly, and notice what you stop paying attention to. Doing the histogram `2 1 5 6 2 3` by hand, people stop thinking about the 5 and the 6 as soon as the next 2 arrives, because nothing to the right can stretch past it at their height. That forgetting is the stack popping. What your hand skips, the program can skip.

## 5. Change the question

When the problem as asked won't move, ask a nearby one.

- **Decide instead of optimise.** "What's the smallest largest load?" is hard; "can it be done with no load above *L*?" is often easy, and if the answer flips only once, halving over *L* finds the best.
- **Fix one end.** For pairs or ranges, fix the right end and ask which left end is best. Often the best left end only moves forwards, which is a window.
- **Turn it round.** Ask what happens last instead of first: which balloon bursts last splits the problem cleanly where the first one doesn't.
- **Make it smaller.** One dimension before two, one translator before *k*, distinct values before duplicates. The small version's answer is often the big one's building block.

## Read the wording

The same words keep pointing at the same questions. These are the categories of [the exercises](../exercises/dsa/README.md).

| If the problem says… | It's usually asking | Read |
| --- | --- | --- |
| "Contiguous", "subarray", "substring", "in a window" | Next in line, over a window, or a running total | [Queues](queues.md), [amortised cost](amortised-cost.md) |
| "Nearest greater", "next smaller", "until something blocks it", brackets | Nesting and undo | [Power and predictability](power-and-predictability.md) |
| "Minimise the maximum", "maximise the minimum", "the smallest *x* such that" | Order and halving, over the answer | [Divide and conquer](divide-and-conquer.md) |
| "The *k*-th", "the median", "the top *k*", "as they arrive" | The most urgent next | [Heaps](heaps.md) |
| "How many later items are smaller", "pairs *i* < *j* where" | Split, solve, combine | [Sorting](sorting.md), [divide and conquer](divide-and-conquer.md) |
| "Starts with", "prefix", many words against one text | Everything with this prefix | [Tries](tries.md) |
| "How many ways", "the cheapest way to", choices that lead back to the same place | Overlapping questions | [Dynamic programming](dynamic-programming.md) |
| "Deadlines", "intervals", "schedule", "at least one each" | The best step now | [Greedy algorithms](greedy.md) |
| "Prerequisites", "reachable", "connected", "the cheapest route" | What connects to what | [Graphs](graphs.md) |
| "Is this valid", "parse", "matches this pattern" | Which state, what next | [State machines](state-machines.md) |
| "Every operation in constant time" | Build a structure for the pattern | [Choosing a data structure](choosing.md) |

## Practise recognising, not remembering

After each problem, write one line: *the clue was ___, the waste in the slow answer was ___, and the move was ___.* File it under the clue. A week later, try the problem again from the clue alone. Every exercise here ends its solution with that line, in a section called *How you could have found it*.

If you've been stuck for twenty minutes, open a hint. Reading a solution you couldn't have found isn't failing; it's how the collection grows, as long as you file what you read.

## Where it gets misapplied

- **Matching words without checking the condition.** "Subarray" suggests a window, but a window only works if growing it never makes the answer worse. With negative numbers it can, which is the whole difficulty of [the shortest good run](../exercises/dsa/shortest-subarray-with-sum-at-least-k.md).
- **Remembering solutions by name.** A problem remembered as "LeetCode 84" doesn't come to mind when the next one is about skylines. A problem remembered as "nearest shorter on each side" does.
- **Skipping the slow answer.** It's the thing you improve, and in an interview it's a correct answer to fall back on.
- **Optimising past the target.** If the size allows *n* log *n*, a linear answer that took an hour longer to find was an hour spent on nothing.
- **The mirror:** refusing to look at hints or solutions until you've invented everything yourself. Some of these ideas took their discoverers years.

## Resources

1. George Pólya, *How to Solve It* (start here: the original list of questions to ask when stuck, written for mathematics in 1945, and just as good for programs).
2. Jon Bentley, *Programming Pearls* (go deeper: the column on algorithm design takes one problem from a cubic answer to a linear one, a step at a time, each step removing a kind of waste).
3. Antti Laaksonen, *Guide to Competitive Programming* (reference: the techniques, with the input sizes each one suits).
