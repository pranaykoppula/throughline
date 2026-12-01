# How was I supposed to think of that design?

Last reviewed: 2026-12-01

A guide page, not a concept page: no story of its own. [How to approach a design](approach.md) gives the steps; this page is about the moment a finished design looks obvious and you can't see how anyone got there. Usually they didn't get there by cleverness. One or two numbers and one sentence in the requirements forced most of it, and the rest was choosing between what was left.

## The honest answer

A good design is mostly a plain design that met its numbers and broke, and was mended where it broke. The experienced designer's advantage is knowing where to look for the break before building anything, and having a few well-worn mends for each kind. Both can be learned from cases, as long as each case is filed under what forced its design, not under the name of the system.

## 1. Find the ratio furthest from one

Most of a design bends around whichever ratio is most lopsided. Work out the ratios from the numbers ([estimates](estimates.md)) and look for the extreme one.

| If this is far from one | The design usually | Read |
| --- | --- | --- |
| Reads to writes | Precomputes or caches what's read, and keeps the writes plain | [Caching](../performance/caching.md), [access patterns](../data/access-patterns.md) |
| Peak to average, or demand to supply | Puts a line in front and lets work through at the rate it can be done | [Rate limiting and backpressure](rate-limiting.md), [queueing](../performance/queueing.md) |
| The biggest user, key or place to a typical one | Treats the big ones differently, so no single one is in every request's path | [Partitioning](../data/partitioning.md), [growth](../dsa/growth.md) |
| Data to memory, or data to one machine | Splits the data, and chooses the split by how it's asked for | [Partitioning](../data/partitioning.md), [data gravity](../data/data-gravity.md) |
| How long the work takes to how long a person will wait | Hands the work off, and tells the person later | [Asynchronous work](async-work.md) |

## 2. Find the word "never"

Look for "never", "exactly once", "always" or "at most" in the requirements. That sentence is an invariant, and invariants decide more of a design than anything else, because they can't be traded away under load. Almost every way of keeping one comes down to two moves: make the step that could break it a single operation at a single owner, and make anything that might be repeated safe to repeat ([consensus](consensus.md), [idempotency](idempotency.md)). A check followed by a separate write is the shape that breaks it.

## 3. Find the slow thing someone waits for

Find each step that's slow or unreliable, such as a payment, a third-party call, a video encode or a person deciding. Each one either moves off the path the user waits on, or gets a time limit and a plan for when the limit is reached ([timeouts](timeouts.md), [sagas](sagas.md)). Anything held while it happens, such as a seat or a lock, needs an expiry.

## 4. Find what's allowed to be stale or rough

Everything the requirements let be a little out of date, approximate or late is where the cheap parts go: caches, precomputed results, samples, summaries, batches ([batch or stream](batch-or-stream.md), [exact or approximate](../dsa/exact-or-approximate.md)). Asking for this explicitly is worth more than any technique, because the people who'll use the system usually allow more than engineers assume.

## 5. Break the plain design with the numbers

Then follow [the steps](approach.md): the plainest design that meets the numbers, and the one limit that binds first at ten times the size. The first four questions tell you where to push.

## Read the case

The same phrases keep forcing the same shapes. Each row points at cases where it decided the design.

| If the case says… | It usually forces | Cases |
| --- | --- | --- |
| Many more reads than writes, and a little staleness is fine | Precompute or cache the read | [The final whistle](../exercises/design/social-feed.md), [the café round the corner](../exercises/design/places-near-me.md), [who's in the top hundred](../exercises/design/live-leaderboard.md) |
| Everyone arrives at once, or demand far beyond supply | A waiting line in front, admitting at the rate the system can serve | [Ten o'clock on Friday](../exercises/design/flash-ticket-sale.md), [every hour, on the hour](../exercises/design/job-scheduler.md) |
| "Never twice", "exactly once", money | One conditional write at one owner, and an idempotency key on everything retried | [The tutors' wages](../exercises/design/payments-ledger.md), [every click, once](../exercises/design/ad-click-counter.md), [ten o'clock on Friday](../exercises/design/flash-ticket-sale.md) |
| A few accounts or keys far bigger than the rest | Different handling for the big ones: pull instead of push, or a hot key split and recombined | [The final whistle](../exercises/design/social-feed.md), [every click, once](../exercises/design/ad-click-counter.md) |
| "Near me" | Space divided into cells; search the cell and its neighbours | [The café round the corner](../exercises/design/places-near-me.md), [the nearest car](../exercises/design/ride-hailing.md) |
| Work longer than anyone will wait | A queue, workers, and a way to tell the person when it's done | [The lecture that buffered](../exercises/design/video-streaming.md), [the crawl](../exercises/design/web-crawler.md) |
| Several people or devices changing the same thing | A decision about how copies merge, and no trust in clocks | [Two cursors, one sentence](../exercises/design/shared-document.md), [the three laptops](../exercises/design/file-sync.md), [the school's messages](../exercises/design/group-chat.md) |
| A total or a percentile over a flood of events | Summaries that can be merged, built as events arrive | [A million numbers a second](../exercises/design/metrics-monitoring.md), [every click, once](../exercises/design/ad-click-counter.md) |
| Several services that must all succeed, or all be undone | A saga, with a way back for each step | [The tutors' wages](../exercises/design/payments-ledger.md), [ten o'clock on Friday](../exercises/design/flash-ticket-sale.md) |
| One limit shared by many servers | One place that counts, or per-server shares that are nearly right | [A hundred requests a minute](../exercises/design/shared-rate-limiter.md) |
| Large files, changed a little at a time | Split into blocks named by their hash, and move only the blocks that changed | [The three laptops](../exercises/design/file-sync.md) |
| Suggestions as someone types | Precomputed answers for each prefix, close to the user | [Three letters in](../exercises/design/search-as-you-type.md) |

## Practise recognising, not remembering

After each case, write one line: *the number that decided it was ___, the sentence that couldn't bend was ___, and the move was ___.* File the case under those, not under "design a ticket site". Each case here ends its designs with that line, in a section called *How you could have found it*.

## Where it gets misapplied

- **Reaching for the shape before the number.** A waiting room, a cache or a queue is only right if the ratio behind it is really lopsided. Work out the ratio first.
- **Remembering systems by name.** "Design Twitter" is remembered; "the biggest account is a million times the typical one" is what transfers.
- **Treating every requirement as an invariant.** Most things can be a little late or a little wrong. Only a few sentences really say "never".
- **The mirror:** designing from first principles every time, ignoring the mends that thousands of systems have already tested.

## Resources

1. Martin Kleppmann, *Designing Data-Intensive Applications* (start here: each chapter is a family of mends, with what each one costs).
2. Alex Xu, *System Design Interview* (reference: worked cases to file under their deciding numbers).
