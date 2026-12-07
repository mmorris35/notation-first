# notation-first

Every math symbol gets two things before any concept is taught with it:

1. **The rule** — crisp, deterministic, always true. No exceptions, no "it depends."
2. **The story** — where the symbol came from and why it looks the way it does.

## Why this exists

Math classes teach notation and concept at the same time, and assume the notation
will just sink in through exposure. For some learners that works. For others —
learners who are strong at explicit, rule-based systems (grammar, language
structure, accent rules) but were never taught math notation as its own skill —
that assumption fails, and the failure gets misread as "bad at math" when the
real gap is narrower: nobody ever taught the alphabet before asking for essays.

This project teaches the alphabet first.

## Lessons (the actual learning path, start here)

1. [Variables & equations](lessons/01-variables.md) — what a letter is actually
   doing, and why `f(x)` is just your own "black box, in/out" idea with a
   math name

## Entries

### √ — the radical sign (square root)

**Rule:** √x means "the non-negative number which, multiplied by itself, gives x."
The bar extends over everything being rooted — if it's not under the bar, it's
not under the root.

**Story:** The hook shape is a stylized cursive lowercase "r" — for Latin
*radix*, "root." Christoff Rudolff introduced it in 1525 (*Coss*). The bar on
top (the vinculum) was added over a hundred years later, by Descartes in 1637,
specifically to show how much of an expression the root covers — before that,
mathematicians had no clean way to show √(x+y) as distinct from √x + y.

### = — the equals sign

**Rule:** Everything on the left has the same value as everything on the right.
Not "becomes," not "leads to" — IS.

**Story:** Invented by Welsh mathematician Robert Recorde in 1557. His own
stated reason: "bicause noe 2 thynges can be moare equalle" than two parallel
lines of the same length. He was tired of writing "is equal to" over and over.

### ∫ — the integral sign

**Rule:** ∫f(x)dx adds up infinitely many infinitesimally thin slices of f(x),
each of width dx, across the range given.

**Story:** Leibniz stretched out the letter "S" — for Latin *summa*, "sum" —
because integration is fundamentally just summing infinitely many tiny pieces.

### dy/dx — Leibniz's differential notation

**Rule:** dy/dx means "the rate y is changing, per unit change in x" — not
literally a fraction, but designed to behave like one in most operations
(chain rule, substitution) on purpose.

**Story:** Leibniz built this notation deliberately to look and act like a
fraction, for teachability and algebraic manipulation. Newton had a competing
notation (a dot over the variable, ẏ) which lost out largely because it didn't
extend cleanly to multiple variables or higher-order derivatives.

### × — the multiplication cross

**Rule:** Combine two quantities by scaling one by the other.

**Story:** Introduced by William Oughtred in 1631 — an oblique cross, likely
drawn from the St. Andrew's cross.

### π — pi

**Rule:** The ratio of a circle's circumference to its diameter. Always the
same number, for every circle, regardless of size.

**Story:** First letter of the Greek word for "periphery" / "perimeter" —
literally named for what it measures. Popularized by William Jones in 1706,
made the universal standard by Euler shortly after.

### ∞ — infinity

**Rule:** Not a number. A direction — "without bound, larger than any number
you could name."

**Story:** John Wallis introduced the symbol in 1655, likely adapting an old
Roman numeral form that was already loosely used to mean "a very large,
indefinite number."

## The precalc → calculus bridge

Precalc curves (y = f(x)) are the raw material. Calculus is the machine that
keeps deriving new quantities from that same curve by doing more to it:

- **Curve** (precalc): just a line on 2D paper.
- **Area under the curve** (basic integration): still 2D — a flat region
  bounded by the curve.
- **Volume of revolution** (disk/shell method): spin that 2D area around an
  axis, sweeping it through a third dimension, and integration gives you the
  resulting solid's volume.

The third dimension doesn't appear automatically — it gets added by an
explicit operation (rotation). But the pattern holds at every level: calculus
keeps building new dimensions and new quantities (length → area → volume) out
of the same curve, by doing one more deliberate thing to it.

## Status

Early. First entries drafted 2026-12-07. More symbols, more stories, and
eventually interactive notation drills to come.
