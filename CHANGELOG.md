<div align="center">
  <a href="README.md"><img src="assets/Miru.png" alt="MiruScriptX" height="44"></a>
</div>

# Changelog

All notable changes to MiruScriptX are recorded here. The format is based on
Keep a Changelog (https://keepachangelog.com), and the project aims to follow
semantic versioning.

## 2.1.0 (2026-08-24)

### Added

- **`mod(n, d)`, a floored remainder.** Closes #44. `%` truncates toward zero,
  so `-7 % 3` is `-1`. That is correct for division and stays put under the
  stability guarantee. Wrapping arithmetic wants the other answer: a ring
  buffer, a clock face, a board that joins at the edges. Each of those had to
  be written `((n % d) + d) % d`. `mod` is that form under one name. The sign
  follows the divisor (`mod(-1, 10)` is `9`, `mod(1, -10)` is `-9`), a zero
  divisor refuses with the same words `%` uses, and floats match because `%`
  already accepts them.

  The float form is built on `%` rather than on `a - d * floor(a / d)`. The
  textbook spelling evaluates `inf * 0.0` for an infinite divisor, so
  `mod(1.0, inf)` answered `nan` where `%` answers `1.0` and where the two
  definitions agree anyway, and for a large quotient it multiplies a rounded
  division back up, so `mod(1e20, 3.0)` answered `0.0` where the answer is `1`.
  An infinite dividend has no floored remainder and is refused, the way `sqrt`
  and `pow` refuse rather than inventing a `nan`.

## 2.0.0 (2026-08-17)

**The language stops making exceptions for itself.** Version 1 kept one promise
from 1.0 to 1.12: a program correct on 1.0 was correct on every later 1.x. This
release breaks it, deliberately and in a listed way.

**A version 1 program does not run here without a look.** `miru migrate -w`
renames what it can and reports what it will not touch, and it reads a version 1
program on purpose, so it works from this binary and you can upgrade first.
[Migrating to version 2](docs/migrating-to-2.md) is the guide; section 7 of the
[stability guarantee](docs/stability.md) is the reason.

The guarantee starts again here, unchanged in shape: a program correct on 2.0 is
correct on every later 2.x.

### Added

- **`match`, with guards and several cases per arm.** Closes #48. Branching on
  one value meant naming it once per arm and hoping the arms stayed about the
  same thing:

  ```
  match pressed {
    "left" if fits(x - 1)  { x = x - 1 }
    "right" if fits(x + 1) { x = x + 1 }
    "q", "ctrl+c", "escape" { running = false }
    else { }
  }
  ```

  **The guards and the multi-case arms are why this waited.** The issue was
  filed for three `else if` chains in the example games, and checking them
  found that every one carries an extra predicate and the quit checks want
  three values in one arm. A `match` on the value alone would have fixed none
  of the code it was filed for.

  Like `if`, it is a statement or an expression and the position decides which.
  As an expression its value is the arm's, and each arm holds one expression:

  ```
  let name = match code {
    1 { "one" }
    2, 3 { "a few" }
    else { "many" }
  }
  ```

  Settled, and written into section 5.8.3 of the specification rather than left
  to be discovered: the subject is evaluated once; cases are compared with `==`
  and nothing new decides what equal means; arms are tried in order and there is
  **no fallthrough**; `else` is last, singular, and takes no guard; **a value no
  arm takes is an error** rather than a silent skip; and `break` inside a
  `match` belongs to the loop around it, because a `match` is not a loop.

  There is no duplicate-case check. Two arms with one case that differ by guard
  is a reasonable thing to write, so a duplicate is not by itself a mistake.

  A case is an expression, not a binding pattern. `case` stays reserved and
  unused, so a later release can give the binding form its own word rather than
  changing what `match v { [1, 2] { .. } }` already means.

- **A parameter can have a default, and a function can take any number of
  arguments.** Closes #45 and #50, which are one complaint written twice: the
  language uses both shapes in its own builtins and offered neither to a
  program.

  ```
  fn greet(name, greeting = "Hello") {
    return greeting + ", " + name + "!"
  }

  fn log_all(prefix, ...rest) {
    for m in rest { print(prefix + m) }
  }
  ```

  **A default is evaluated at each call that leaves it out**, not once when the
  function is defined. `fn f(t = now())` gives the time of the call, and
  `fn f(a = [])` gives a new array every time rather than one array shared by
  every call, which is the trap Python is known for. A default may name a
  parameter written before it: `fn span(from, to = from + 10)` works.

  `...rest` is an ordinary array, so nothing new appears in the value model.
  Two rules are syntax errors, and both exist so a call matches by position:
  a parameter without a default cannot follow one with a default, and nothing
  can follow `...rest`.

  A callback reaches the same code, so `map`, `filter`, `reduce` and `sort`
  take a function of either shape without a special case.

### Changed

- **Four builtins refuse rather than inventing an answer.** Each was a place the
  language did something the rest of it would not, and none could be corrected
  inside version 1. Closes #52, whose other half shipped with the negative index
  below.

  **`pow` refuses a negative base with a fractional exponent**, which is the
  same question `sqrt` refuses and used to answer with `nan`:

  ```
  sqrt(-1)          // was an error
  pow(-8.0, 0.5)    // was nan, and is now an error
  ```

  A `nan` travels through every operation that touches it and surfaces at a line
  with no connection to the one that made it, which is what the refusal exists
  to prevent. A `nan` that arrived in an argument is still carried, because
  carrying one a program already has is not inventing one.

  **`int`, `floor`, `ceil` and `round` refuse a float too large for an
  integer.** All four cast without checking, and that cast saturates, so
  `int(float("1e300"))` answered `9223372036854775807` and `int(pow(2.0, 63.0))`
  was off by one. `abs`, `sum`, `product` and `pow` all refuse an overflow, and
  section 5 of the specification says every integer operation tests for one.

  **`map`, `filter` and `reduce` check their function argument before looking at
  an element**, which `sort` always did. `map([], nil)` answered `[]`, because
  an empty array makes no call and nothing ever looked: one of the four builtins
  in section 8.8 checked its arguments and three checked them by accident.

  **`pad_left` and `pad_right` gain `repeat`'s size limit.** All three build a
  run of one character. `repeat` refused a result over ten million characters
  with a sentence; the other two had no refusal path at all, so
  `pad_left("", 9223372036854775807)` asked for the process to fail in a way the
  program could not see, which section 2.6 of the guarantee says does not
  happen.

  **`remove` on an absent key is unchanged**, and that is a decision rather than
  an oversight. It gives `nil` where `pop` refuses an empty array, so it is the
  fifth place in this family. Making it refuse would cost the "remove if
  present" idiom, and the real cause is that `m[k]` cannot tell a stored `nil`
  from an absent key at all. Fixing `remove` alone treats a symptom.

- **A negative index counts from the end.** `-1` is the last element, `-2` the
  one before it, and `-len` the first, everywhere the language takes a
  position:

  ```
  let a = [1, 2, 3, 4]
  a[-1]                 // 4
  "hello"[-1]           // "o"
  slice(a, -2, 4)       // [3, 4]
  slice(a, 1, -1)       // [2, 3]
  insert(a, -1, 9)      // [1, 2, 3, 9, 4]
  ```

  Version 1 refused `a[-1]` and `s[-1]`, and `slice` clamped a negative bound to
  `0` without saying so. The refusal was kept deliberately, and 1.9's note in
  the source said why: a refusal can become a meaning and a meaning cannot
  become a refusal. This is the release that takes it.

  `insert` accepts one position more than `[]` does, because there is one more
  place to put an element than there are elements. `slice` still limits rather
  than refusing, before and after counting back, because a slice names a stretch
  and asking for more than there is means "as much as there is".

- **`index_of` and `find` give `nil` rather than `-1`.** This is the same change
  as the one above rather than a second one. `-1` was a safe way to say "not
  here" only while no index could be negative:

  ```
  let i = index_of(items, missing)
  items[i]        // version 1: an error. Without this change: the last element.
  ```

  A wrong answer would have replaced an error, which is the failure this
  language refuses everywhere else, so shipping the two apart was never an
  option. `nil` is not an index, so the mistake still stops.

  A program that tested `== -1` must test `== nil`. `miru migrate` reports every
  call site; it cannot rewrite them, because whether the result is compared or
  used is not something a tool can decide.

- **The arity error says what the function wants.** It named one count and
  spelled it `argument(s)`, which is what a message says when nobody has
  decided between the two spellings. A function can now want a range or a
  minimum, so there were three shapes to add and a plural to settle:

  ```
  function f expects 1 argument but received 0
  function f expects 1 to 2 arguments but received 3
  function f expects at least 2 arguments but received 1
  ```

  A range is always plural, because it names more than one acceptable count.
  The builtins say it the same way, `sort` included, so one mistake does not
  get two spellings depending on which kind of function it was.

## 1.12.0 (2026-08-16)

**The last version 1.** It adds nothing to the language, closes the two defects
an audit aimed at version 2 turned up, and ships the way across. Every program
that is correct on 1.0 is correct here, which is the whole of what the
[stability guarantee](docs/stability.md) promised. Its new section 7 says where
version 1 ends and what version 2 changes.

### Added

- **`miru migrate`, the off-ramp to version 2.0.** Version 2.0 turns sixteen
  ordinary identifiers into keywords, and a 2.0 binary cannot read a program
  that uses one as a name. So the tool that fixes such a program has to ship
  before the release that breaks it, and this is it.

  ```
  miru migrate old.miru        # say what 2.0 changes, and change nothing
  miru migrate -w old.miru     # rename what it can, and report the rest
  ```

  It renames, because a rename is decidable. It **will not touch a call whose
  meaning changes**, because deciding those needs to know what a value will be
  when the program runs. Those come back as a line number and a sentence:
  `slice` with a bound that could be negative, which clamps to 0 today and will
  count from the end, and `index_of` and `find`, which return `-1` today and
  will return `nil`.

  The rewrite works from token positions rather than by reprinting the program,
  so nothing moves except the names that had to. The diff a person reviews is
  the rename and nothing else, which is the difference between a migration you
  can check and one you have to trust.

### Fixed

- **An `import` alias that was a builtin's name replaced that builtin for every
  file in the program.** `import "./m.miru" as print` bound the module to the
  builtin's own slot, and builtin slots are shared by every module, so a file
  that never mentioned the alias lost `print`:

  ```
  import "./b.miru" as b
  import "./m.miru" as print
  b.shout("hello")
  // miru: error (./b.miru, line 2, column 3): a map is not callable
  //   in shout, called from line 3
  ```

  Section 7.6 of the [specification](docs/specification.md) already said what
  should happen: "A module that declares the name of a builtin changes that name
  for itself only." Version 1.0 made that true for `let` and for assignment and
  missed the third way a name gets introduced. An alias now takes a slot of its
  own, so the importing file sees its module and every other file still sees the
  builtin.

- **`min` and `max` gave the wrong answer for two large integers.** Both
  compared through a float, and two integers far enough apart to matter round to
  the same float, so the first argument won:

  ```
  max(9223372036854775806, 9223372036854775807)   // 9223372036854775806
  9223372036854775806 < 9223372036854775807       // true
  ```

  `<` and `sort` were both exact, so the language disagreed with itself about
  which of two numbers is larger. `min` and `max` now compare the way `sort`
  does, through the one type that decides how a set of values is ordered, which
  is what that type was extracted for.

- **The playground's caret drifted out of its line.** The highlighted text and
  the textarea over it stepped different amounts per line, so the caret met the
  text on line one and sat a pixel lower on each line after it. Far enough down
  a file it straddled two lines, which is what "the cursor is bigger than the
  line" looks like.

  A browser's own stylesheet sets `code { font-family: monospace }`, and that
  beats inheritance, so the one element holding the highlighted text rendered in
  a different font from the textarea and the gutter. Measured in Chromium: the
  gutter and the caret stepped 21.43px per line and the text stepped 22.43px, a
  full line apart by line 22. All three reported the same computed
  `line-height`, which is why reading the stylesheet did not show it.

  `#highlight code` now inherits its font rather than being left to the browser,
  and the three layers step together to the pixel.

## 1.11.0 (2026-08-09)

One addition, and one documented inconsistency. `let x = if ..` was a parse
error before this release, so no program that ran on 1.0 means anything
different here, and section 2.1 of the
[stability guarantee](docs/stability.md) covers it.

### Added

- **`if` gives a value.** Choosing between two values took four lines and a name
  that had to be mutable:

  ```
  let step = "left"
  if target > 3 {
    step = "right"
  }
  ```

  It is now `let step = if target > 3 { "right" } else { "left" }`.

  **There is no `? :`, and there will not be.** The two are alternatives rather
  than steps: section 2.1 does not permit removing syntax, so shipping both
  would leave the language with two ways to say one thing forever. `try` was
  already a keyword-led construct that gives a value, and section 1.4 of the
  specification is "One word for one thing".

  **Which form you get depends only on position.** An `if` at the start of a
  statement is the statement it always was, so `fn f() { 1 }` still returns
  `nil` and an `if` statement still needs no `else`. Scoping the rule to blocks
  rather than to position would have changed both, and section 5 of the
  guarantee puts that in version 2.

  **Used as a value it needs an `else`**, because there is no value when the
  condition is false and `nil` would invent one. **Each arm holds one
  expression.** An arm that holds statements is an error today, so a later
  release can allow one; the reverse is not true, and the f-string took the
  same shape in 1.9.

  It is a primary, so `if c { 1 } else { 2 } + 3` adds 3 to the result, and
  `else if` chains read as one choice. `keys.miru`, `life.miru`, and
  `snake.miru` now append the character they chose rather than choosing which
  line to run.

### Documented

- **`pow` gives `nan`** when the base is negative and the exponent is a float
  that is not a whole number. Section 5.2.1 listed three operations that can
  produce an infinity or a not-a-number and there are four.

  `pow(-8.0, 0.5)` and `sqrt(-1)` ask the same question and are answered two
  ways: `sqrt` refuses, `pow` hands back a value that travels through every
  arithmetic operation it touches. `pow` is documented rather than corrected,
  because section 2.3 does not permit changing what a builtin does. A `pow`
  that refuses needs version 2, and
  [#52](https://github.com/Stiven-Gjekaj/MiruScriptX/issues/52) is waiting to
  carry it there.

## 1.10.0 (2026-08-09)

Four additions, and one theme: **arrays and maps, said once.** Share or copy,
walk a map's entries, take a pair apart, count in either direction. Each was an
error before this release, so no program that ran on 1.0 means anything
different here. Section 2.1 of the
[stability guarantee](docs/stability.md) is the rule, and it is why none of this
needed a version 2.

### Added

- **`copy(v)`** gives an array or a map that shares nothing with the original.
  `let b = a` shares, so `b[0] = 99` changed `a`, and the way to avoid that was
  `slice(a, 0, len(a))`, which is "slice the whole thing" and says copy without
  saying it. `examples/tetris.miru` carried one with a comment explaining why.

  **It is shallow, and named so it cannot be mistaken for deep.** A grid is an
  array of arrays, and `copy(grid)` gives a new outer array holding the same
  rows; `map(grid, copy)` is the documented way to copy a grid. A deep form can
  be added later under section 2.3; a shallow `copy` that quietly started
  copying deeply could not. A naive deep copy also walks straight into the
  self-referential-value guards that v1.0 spent a milestone building.

  A string, a number, a boolean, and `nil` are values already, so `copy` gives
  them back unchanged rather than refusing.

- **`range` takes a step**, so a loop can count down. `range(5, 0)` is `[]` and
  has to stay `[]` under section 2.3, so a descending `for` could not be written
  at all, and a `while` with a counter was the whole answer. `range(5, 0, -1)` is
  now `[5, 4, 3, 2, 1]`.

  **A step of `0` refuses**, because it describes a loop that never ends. A step
  whose sign disagrees with the bounds gives an empty array rather than an
  error, which is what `range(5, 0)` already did.

- **`for key, value in map`** walks a map's entries directly. It took
  `for key in keys(m)` and then an index: three mentions of the collection to do
  one thing, and a second lookup of a key the loop had already found.
  `for index, element in array` does the same for an array's positions.

  The keys come in the order `keys` gives, which section 4.3 fixes as sorted.
  Both read the same order from the same place, so the two cannot drift.

  **One variable over a map is still an error**, and for the reason it always
  was: a key and a value are each a reasonable reading of `for x in m`, so
  choosing either silently makes half of all readers wrong, and section 2.3
  would then freeze the coin flip. What is new is that the refusal names both
  ways to say what was meant.

- **`let [x, y] = pair`** takes an array apart. A function returns one value, so
  anything returning two returns an array, and the caller took it apart by
  index. `examples/tetris.miru` was written in `cell[0]` and `cell[1]`
  throughout: the same coordinate spelled two ways that a reader has to keep
  straight. It is written `[x, y]` now, and so is `snake.miru`.

  **A pattern is a binding target, and both `let` and `for` bind**, so both take
  one: `for [x, y] in cells`, and `for i, [x, y] in cells` for the position as
  well. Nesting is not a case of its own either, because `let [[a, b], c]` falls out of
  the pattern being recursive.

  **A length mismatch refuses, naming both lengths.** Padding with `nil` would
  turn a changed return value into a `nil` several lines away instead of an
  error on the line that is wrong. The caret lands under the value that did not
  fit.

  Two omissions, recorded in section 5.8.1 as omissions rather than left to look
  like oversights. **A map is not taken apart**, because `let {name, age} = person` has
  its own question about an absent key. **An assignment does not take an array
  apart**, because `[a, m.x, arr[0]] = ...` raises what a mixed target should mean.
  Both are errors today, so both stay additive later.

## 1.9.0 (2026-08-08)

Six additions and one fix. Every addition was an error before this release, so
no program that ran on 1.0 means anything different here. Section 2.1 of the
[stability guarantee](docs/stability.md) is the rule, and it is why none of this
needed a version 2.

### Added

- **`f"..."` interpolates a name.** `f"{name} scored {score}"` renders each name
  with `str` and joins the pieces.

  **The prefix is the feature.** `print("n is ${n}")` is a working program that
  prints the braces, so interpolating a plain literal would change what an
  existing program means. `f"` was a parse error, so this costs nothing. Only a
  bare name goes between the braces: an expression stays an error, and a later
  release can allow it, where the reverse is not possible.

  An unknown name reports at its own line and column, so the caret lands inside
  the string on the name, and the "did you mean" suggestion works there too.
  `{{` and `}}` are the literal braces. `miru fmt` prints an f-string back as
  one.

- **Compound assignment**: `+=`, `-=`, `*=`, `/=`, `%=`, on a name, an element,
  or a field. The 38 self-assignments in `examples/` are written this way now.

  **Each part of the target is worked out once.** `a[next()] += 1` calls `next`
  a single time. That is the reason this is a statement of its own rather than
  a rewrite into `a[next()] = a[next()] + 1`, which calls it twice, reads one
  element and writes another. It is a statement rather than an expression, so
  `let y = (x += 1)` stays the error it was.

- **`s[0]` reads a character**, as a one-character string. Characters and not
  bytes, so `"a\u{1F600}b"[1]` is the whole emoji, matching `len`, `find`,
  `slice`, and `split(s, "")`. Past the end is an error naming the length,
  rather than `nil`, because an absent map key is already `nil`. A negative
  index is an error rather than counting from the end.

- **`ord(s)` and `chr(n)`** convert between a character and its code point, and
  `chr(ord(c))` is `c` for every character. `chr` refuses exactly what a
  `\u{...}` escape refuses, in the same words, because it consults the same
  test: `chr(0xD800)` gives `'\u{D800}' is not a character`. `ord` takes one
  character, so `ord("hello")` is an error rather than `104`.

- **`repeat(s, n)`**, and **`pad_left`** and **`pad_right`** to a width. The
  fill goes where the name says, so `pad_left` lines text up on the right, which
  is what a column of numbers wants. A string already at the width comes back
  unchanged rather than cut. Widths count characters, as `len` does.

- **A fourth game**: [`tetris.miru`](examples/tetris.miru), which needed no
  change to the language, because 1.8 had shipped everything it uses.

  **Turning a piece needs no trigonometry.** On a grid a quarter turn is not an
  angle, it is a swap: the cell at `(x, y)` lands at `(box - 1 - y, x)`.
  Clearing a full row is array work, using the `+` that 1.8 added. It is also
  the first example whose board is a grid it both reads and writes.

  It takes a seed from the command line, and a second number setting how many
  ticks a piece takes to fall, so `miru run examples/tetris.miru 7 4` is the
  same game twice as fast.

### Fixed

- **An escape sequence split across two reads is no longer lost on Windows.**
  `read_key` fills its buffer sixteen bytes at a time and an arrow key is three,
  so a burst of six put five whole keys and a stray escape in one read. Unix
  fetched the rest by polling; Windows returned nothing, the stray decoded as
  Escape, and any program that quits on Escape quit in the middle of its input.

  The fix needed nothing new: `stdin_is_ready` has answered "would a read
  block?" since 1.8, dispatching on the handle type, and `read_bytes_soon` now
  asks it. Escape pressed alone at a console still reads as Escape.

  `src/keyboard.rs` had predicted this in a comment and judged it unlikely,
  reasoning that a pipe delivers far more than one key. It does, and stops at
  sixteen bytes.

- **The editor grammar had been missing eight builtins since 1.8.** Every
  drawing builtin (`sleep`, `key_ready`, `clear`, `move_to`, `hide_cursor`,
  `show_cursor`, `term_size`, and `insert`) was absent, so anyone with the
  VS Code extension installed read the newest part of the language in plain
  text. `scripts/build_grammar.sh` generates that list and simply had not been
  run.

  CI now checks it, because the script's own comment had predicted the drift and
  being generated was not enough to prevent it. `editors/README.md` said 53
  builtins, last true in 1.6, and is now generated-count accurate.

## 1.8.0 (2026-08-06)

> Folded in before this version was ever released: the entries below describe
> 1.8.0 as it ships, not a later correction to it.

### Added

- **Three games**: [`life.miru`](examples/life.miru),
  [`snake.miru`](examples/snake.miru), and [`pong.miru`](examples/pong.miru).

  Snake is the program this release was built from. Everything in it that was
  impossible in 1.7 is one of the things below.

  Pong is the one that shows the point: its ball moves every tick whether or
  not anything is pressed. Its test holds standard input open and silent for
  700ms and counts frames, and it drew eleven. Built on `read_key` alone it would
  have drawn one and stopped dead inside the read, which is the shape every
  game had before this release.

  **They run in a terminal, not in the playground**, which refuses `sleep`,
  `key_ready`, and `clear`. Making a paced loop work in a browser needs a
  virtual machine that yields to the event loop, which is a redesign rather
  than a builtin.

- **`+` joins two arrays**, and **`insert(array, index, value)`** puts a value
  anywhere rather than only at the end.

  ```
  print([1, 2] + [3])       // [1, 2, 3]

  let queue = ["b", "c"]
  insert(queue, 0, "a")     // ["a", "b", "c"]
  ```

  Adding gives a **new** array and changes neither operand. `push` remains the
  spelling for growing an array you already have. Only array with array; every
  other pairing stays the error it was.

  `insert` takes an index from `0` to the length, where the length appends.
  Past that is an error rather than a quiet append, following indexing rather
  than `slice`: `slice` clamps because a range asking for more than exists can
  give what exists, but a position past the end is arithmetic that went wrong.

- **A terminal to draw on**: `clear`, `move_to`, `hide_cursor`, `show_cursor`,
  and `term_size`. A fourth capability beside the file system, the clock, and
  the keyboard.

  `print` puts a line below the last one, which is right for a program that
  reports and wrong for one that draws: a picture printed every frame gives a
  column of pictures scrolling past rather than one that appears to move.
  `clear()` empties the screen and homes the cursor, so each frame replaces the
  last.

  `move_to` counts from zero, matching how the language indexes an array, so
  `move_to(0, 0)` is the corner `grid[0][0]` draws at.

  **The cursor comes back when the program ends**, however it ends, by the same
  promise `read_key` already makes about the terminal settings it changes.

  **Where the output is not a terminal, the four drawing calls do nothing.**
  Redirect a game to a file and the file holds the text, not a mess of control
  codes. `term_size` is the exception and fails, because a file has no width
  and a program handed 80 would draw a board that does not fit, by the same
  reasoning that makes `now()` refuse rather than answer 1970. The bundled
  games fix their own size for that reason, which is also what makes them
  testable by piping keys in.

  All five refuse in the playground, which is not a terminal.

- **`key_ready()`**, which says whether `read_key()` would answer without
  waiting.

  `read_key` waits, so a loop built from it advances once per key and not
  otherwise: nothing can move while the person holds still, because the program
  is not running, it is sitting inside a read. Guarding the read turns that
  inside out.

  ```
  while true {
    while key_ready() {          // take everything pressed since the last frame
      let k = read_key()
      if k == nil { break }
      handle(k)
    }
    advance()                    // happens whether or not a key came
    draw()
    sleep(50)
  }
  ```

  **It reports whether a read will wait, not whether a key is down**, and the
  two differ at the end of input, where a read answers `nil` at once, so
  `key_ready()` is `true` there. That is what lets a loop discover that no key
  is ever coming instead of going round forever on a closed stream, and it is
  what makes a game testable: piping a script of keys runs exactly that many
  frames and then ends.

  Where there is no keyboard it refuses rather than answering `false`, because
  "nothing is pressed" would be a claim about a keyboard that exists.

- **`sleep(ms)`**, which does nothing for that many milliseconds.

  This is what lets a loop run at a speed somebody chose. A loop with nothing
  slowing it down runs as fast as the machine allows, measured at 7,918,493
  turns a second on an ordinary one, which pins a processor and makes anything
  drawn inside it flash past at whatever rate the hardware gives.

  A negative duration is an error rather than a wait of no time, because nobody
  means to wait for less than nothing and the usual cause is a subtraction that
  came out backwards. Zero is allowed: that same subtraction reaches zero
  honestly on a frame whose work took exactly as long as the frame.

  **The playground refuses it**, and it is the first thing there that has a
  clock and still cannot be done. A page paints between turns of its event loop,
  so blocking would freeze the tab rather than pace anything. `try` catches the
  refusal. This is why a program that animates is a program for a terminal.

### Changed

- **The playground is redesigned.** It was a plain two-pane page that looked
  like a form.

  A red statement header carries the top of the page, the two panes sit on a
  visible grid drawn in 2px rules with no rounded corner anywhere, and the
  examples moved out of a dropdown into a row of cards that say what each
  program demonstrates and how long it is. A **Reference** tab joins Output and
  Bytecode with the keywords and the builtins somebody needs in the first ten
  minutes. A status bar under the panes gives the version, the exit code, how
  long the run took, and the line count, and the editor has line numbers.

  **A theme toggle**, which the page did not have: it followed the system and
  offered no way to disagree with it. The choice is remembered, and it is set
  before the first paint so the wrong theme never flashes.

  The tag, the description, and the line count on each card come from the
  playground crate rather than from JavaScript, so a card cannot describe a
  program the repository does not have.

  **The page still makes no third-party request.** Archivo is vendored under
  `playground/web/fonts/` as a 34KB variable WOFF2 with its OFL licence beside
  it, rather than linked from a font service, because a page that phones out on
  every load sits badly beside what Share promises about a program never
  leaving the browser.

  Contrast was measured rather than eyeballed, in both themes. Accent-coloured
  text now takes a light step of the ramp on the dark ground instead of the
  dark step it shares with the light ground, which had left the card tags
  unreadable in dark. Everything on the page clears 4.5:1 except the text on
  the red field itself, which reaches 4.20:1 against white: that is the ceiling
  for this red, and closing the gap would mean a different red.

## 1.7.0 (2026-08-05)

### Added

- **Syntax highlighting for editors.** A `.miru` file opened as plain grey text
  everywhere except the browser playground.

  `editors/vscode/` is a TextMate grammar, which Visual Studio Code and Sublime
  Text both read, with `editors/README.md` saying how to install it. It colours
  the same six classes the playground colours, taken from `class_of` in
  `playground/src/lib.rs` rather than decided a second time, so the language
  looks the same in both places. Punctuation and ordinary identifiers stay
  plain.

  The builtin list is generated by `scripts/build_grammar.sh` from
  `BUILTIN_NAMES`, longest name first. **Run it after adding a builtin.**

  There is no automated test, and `editors/README.md` says so. The check is
  `editors/highlight-test.miru`, which holds a line for each rule a grammar
  written from regular expressions gets wrong. It does not run on purpose: two
  of those rules are about syntax errors.

  Closes #14.

- **A share link in the playground.** Showing somebody a program meant sending
  them the text and asking them to paste it in.

  **Share** puts the program in the fragment of the address, the part after the
  `#`, and copies the link. A browser never sends a fragment to a server, so
  neither GitHub Pages nor anybody else is given the program: it travels only in
  the link, wherever the writer chooses to put that.

  The text is compressed with `CompressionStream` before base64url, which is a
  browser API rather than a dependency, because everything under
  `playground/web/` is hand-written and stays that way. `words.miru`, the
  longest example, encodes to 1019 characters against 1669 raw.

  A program is encoded as UTF-8 bytes rather than as a string, so one holding an
  emoji survives. A link past 8000 characters is **refused with a message
  rather than truncated**, since a link that quietly loses the end of a program
  is worse than no link. A damaged fragment gives an empty editor and says so.
  Choosing an example clears the fragment, so a shared program does not come
  back on the next reload.

  The round trip is verified outside a browser, in node. **The page itself has
  no automated test**, as it never has.

  Closes #9.

### Changed

- **Every syntax error is reported, not only the first.** A file with four
  mistakes took four runs to fix, one error at a time.

  ```
  $ miru run broken.miru
  miru: error (line 1, column 5): expected an identifier after 'let' but found '='
      let = 1
          ^
  miru: error (line 3, column 12): expected an expression but found end of line
      let y = 3 +
                 ^
  miru: 4 errors
  ```

  Each keeps the shape section 2.5 of the guarantee promises: its own source
  line and caret. A program with a syntax error still does not run, and the
  exit code is still 1. One mistake still reports one error with no count line.
  The browser playground shows all of them too.

  Three rules limit the report, and section 6.2.1 of the specification is new
  and gives them. Two errors at one position are one error, a run reports at
  most 20, and the report stops after three statements fail in a row with none
  between them that parsed.

  **That last rule exists for a case the issue did not anticipate.** The lexer
  makes no newline token inside `(` or `[`, so that an expression can span
  lines. An unclosed bracket therefore removes every statement separator in the
  rest of the file, nothing after it can end a statement, and one missing paren
  produced twenty errors that buried the real one. The information is gone
  before the parser runs, so recovery cannot restore it; what it can do is
  notice that it is not recovering.

  **A failure to lex is still one error**, because the lexer runs before the
  parser and a program that does not lex is never parsed at all.

  Closes #10.

## 1.6.0 (2026-08-05)

### Added

- **`sort` takes a key function.** Sorting anything but an array of bare
  numbers or strings meant writing a sort in MiruScriptX.

  ```
  sort(people, fn(p) { return p.age })
  sort(["bbb", "a", "cc"], len)                       // any function works
  reverse(sort(scores, fn(x) { return x }))           // decreasing
  ```

  A key function rather than a comparator. The function is asked what to sort
  each element **by**, once per element, and the keys then follow the same
  ordering rules the elements follow in `sort(a)`: all numbers, or all strings.

  **The sort is stable**, and the specification now says so, because that is
  what makes sorting by two keys two passes with the less important key first.

  `sort(a)` is unchanged, and every golden case for it passes untouched.
  `sort(a, nil)` is an error rather than a plain sort.

  Closes #6.

- **`read_key()`.** `input()` waits for a whole line and for Enter, so nothing
  that reacts to a keystroke could be written.

  ```
  while true {
    let key = read_key()
    if key == "left" { move_left() }
    if key == "ctrl+c" { break }
  }
  ```

  A key that makes a character gives that character. Everything else gives a
  name: `up`, `down`, `left`, `right`, `enter`, `tab`, `escape`, `backspace`,
  `delete`, `insert`, `home`, `end`, `pageup`, `pagedown`, `f1` to `f12`, and
  `ctrl+a` to `ctrl+z`. A key with no name gives `unknown` rather than an
  error, so a loop can ignore it. Section 8.11 of the specification has the
  list, and section 2.3 of the guarantee makes it permanent.

  > **While a program reads keys, Control-C does not stop it.** The terminal
  > hands it over as `"ctrl+c"` instead. A program that does not check for it
  > cannot be stopped from the keyboard.

  This is deliberate and the alternative is worse: leaving the signal on would
  end the process without unwinding, so the terminal would be left with no echo
  and the person would have to fix it blind. Taking it off means the restore
  always happens, whether the program finished, failed, or called `exit`.

  Where standard input is not a terminal, `read_key` reads it anyway: a pipe
  has bytes and nothing is buffering a line. The playground has no keyboard at
  all and refuses.

  Closes #32.

- **`examples/keys.miru`**, which moves a marker with the arrow keys. The one
  example the browser playground cannot run.

### Changed

- **Two new direct dependencies that add no crate.** `nix` on unix and
  `windows-sys` on windows, for the raw terminal mode `read_key` needs.
  `rustyline` already brought both, at these versions and with these features,
  so `Cargo.lock` holds the same 76 packages it did before. The README badge
  moves from 2 direct dependencies to 4 and its total is unchanged.

  `crossterm` does the same job and would have added eight or so crates.

- **The test suite runs on Windows and macOS, not only Linux.** CI had one job
  on `ubuntu-latest` while the release workflow built a binary for five
  platforms, so we were shipping a Windows binary that no test had exercised.

  **Every existing test passed on all three platforms on the first run**,
  including the ones most likely to differ: module paths through
  `canonicalize`, which gives a UNC path on Windows, the file builtins, and the
  deep-nesting programs in `tests/never_aborts.rs` that depend on the size of a
  thread stack.

  **It then found two real faults in `read_key`, which arrived later in this
  release**, and neither was visible on Linux:

  - On macOS, a failure to read the terminal settings was matched against one
    specific errno that only Linux reports for a missing terminal, so running
    with input redirected became a hard error.
  - On Windows, a pipe delivers several keys in one read, and reading four
    bytes stopped in the middle of the second escape sequence. The trailing
    escape had no follow-up read to complete it, because Windows has no `poll`
    over standard input, so it decoded as Escape pressed alone and the
    arrow-key example quit at its second key.

  Both are fixed, and the second has a regression test that runs the decoder
  under the Windows condition on any platform.

  A `.gitattributes` landed first, pinning `.miru`, `.txt`, and the other text
  files to LF. A Windows checkout converts line endings by default, and three
  things here read a file's bytes and compare them against text in this
  repository: the `miru fmt` round trip, `examples/words.miru` reading
  `examples/words.txt`, and every golden case.

  Closes #12.

## 1.5.0 (2026-08-04)

### Added

- **`now()`.** The milliseconds since the start of 1970, as an integer. Nothing
  in the language could tell the time before this.

  ```
  let started = now()
  do_the_work()
  print("took", now() - started, "milliseconds")
  ```

  It is the first builtin whose result the program's own source does not
  determine. Every other one gives the same answer each time it is called with
  the same arguments, and a program that has to produce identical output twice
  should not call this one.

  The clock comes from the host, and `now()` fails where there is no clock, in
  the way `read_file` fails where there is no file system. `try` catches it.
  `miru` has a clock, and so does the browser playground, which still has no
  file system: the two are separate capabilities and a host can have either
  without the other.

  **The result is not monotonic.** A clock corrected while a program runs goes
  backwards, so a duration measured across that moment is negative.

- **`random()`, `random_int(low, high)`, and `seed(n)`.** Nothing in the
  language could pick a number before this.

  ```
  print(random())               // a float from 0 up to but not including 1
  print(random_int(1, 6))       // a die: both ends are in the range
  seed(1)                       // the same seed gives the same numbers
  ```

  The generator starts from the clock the first time a program asks, so two
  runs differ. `seed(n)` starts it from `n` instead, which is what makes a
  program that uses chance testable: it can be asserted against exact output
  and still be about chance.

  Where the host has no clock, the generator starts from a fixed value and the
  program repeats its runs. `random` does not refuse there, unlike `now`: a
  wrong time is worse than none, and a repeated number is still a number in the
  right range.

  **Which numbers a seed gives is not part of the stability guarantee**, and
  section 3.8 of it is new and says so. A later 1.x can change the generator.
  What is promised is each builtin's range, and that one seed repeats within
  one release.

  The generator is written in the language's own source rather than taken from
  a crate. It is SplitMix64, about thirty lines of arithmetic.

- **Three example programs.** `examples/` had nine programs, each showing one
  feature, and nothing that looked like a program somebody would write.

  | Example | What it shows |
  | ------- | ------------- |
  | `guess.miru` | A number guessing game: `random_int`, `seed`, and `input` in a loop |
  | `words.miru` | Word frequency over a real file: `read_file`, `split`, and counting in a map |
  | `dice.miru` | Ten thousand rolls of two dice, drawn as a histogram |

  Each one seeds the generator with a literal where it uses chance, so its
  integration test asserts exact output. `dice.miru` is in the browser
  playground; the other two read input or a file, which the page has neither
  of.

  Closes #4.

### Changed

- **A fourth kind of builtin.** `now`, `random`, `random_int`, and `seed` are
  handed neither the output sink nor the file system, so they take a new
  signature, `AmbientFn`, for what a program can ask for that its own source
  does not determine. Nothing about calling one differs.

  This is visible only to somebody embedding the language. The Rust entry
  points `run_source` and `run_source_from` now take a clock alongside the file
  system, and `run_capture_all_with` is a new entry point for a caller that
  wants to supply one. The Rust API is not part of the stability guarantee.

## 1.4.0 (2026-08-03)

### Added

- **`starts_with` and `ends_with`.** Asking about a prefix or a suffix meant
  arithmetic with `slice` and `len`.

  ```
  print(starts_with("hello.miru", "hello"))   // true
  print(ends_with("hello.miru", ".miru"))     // true
  ```

  An empty needle gives `true` and one longer than the string gives `false`.
  Both count characters, as every string builtin here does.

  Closes #1.

- **`sum` and `product`.** Adding an array of numbers meant
  `reduce(xs, fn(acc, n) { return acc + n }, 0)`.

  ```
  print(sum([1, 2, 3]))       // 6
  print(product([2, 3, 4]))   // 24
  ```

  `sum([])` is `0` and `product([])` is `1`. Those are the identity values, and
  they are what let the two compose: the sum of the halves of a split array is
  the sum of the whole however the split fell.

  An array of integers gives an integer and an array holding any float gives a
  float. Integer overflow is an error rather than a wrap, as it is for every
  other integer operation here. Unlike `min` and `max`, neither refuses `NaN`,
  because neither compares.

  Closes #8.

- **A number can group its digits.** `_` is permitted between two digits, in
  the whole part and in the fractional part.

  ```
  let budget = 1_000_000
  let rate = 1.000_5
  ```

  The separator is a mark for a reader and no part of the value, so `1_000` and
  `1000` are one number and `miru fmt` writes the shorter one, in the same way
  it writes `1.5` for `1.50`.

  It has to sit between two digits, so `1_`, `1__0`, and `1_.5` are refused
  with `a digit separator must be between two digits`. This is stricter than
  Rust, which permits the first two. The strict rule is one sentence in the
  specification rather than three, and nothing that was valid becomes invalid:
  each of those was already an error, reported by the parser as an identifier
  the writer never wrote.

  A name can still start with an underscore. `_1` is a variable.

  Closes #2.

- **`CONTRIBUTING.md` says where each kind of change lives.** A map from the
  change you want to make to the files it touches, which was previously
  findable only by reading commits.

  It also records the parts that catch nearly everybody: that
  `docs/language-reference.md` is generated, that `cargo test --workspace` is
  the build check rather than `cargo build`, that the WebAssembly clippy run is
  part of the gate, and that adding a builtin moves three counts which are
  three different numbers.

  Closes #7.

### Fixed

- **`miru fmt` no longer writes a control character into your source.** A file
  holding `"\0"` came back holding a real NUL byte, which no editor shows
  faithfully and a copy and paste loses.

  ```
  $ printf 'let bell = "\\u{7}"\n' > ctrl.miru
  $ miru fmt ctrl.miru | od -c | head -1
  0000000   l   e   t       b   e   l   l       =       "   \   u   {   7
  ```

  The value always survived, so nothing was lost; what was produced was a
  source file that is no longer clean text. True since the formatter shipped in
  v0.3 and reachable only through `\0` until 1.3 added `\u{...}`, which is both
  why nobody hit it and what now fixes it.

  The rule is `\0` for a null, `\u{...}` for every other character in the
  Unicode category `Cc`, and everything else unchanged. **An emoji still writes
  as itself.**

  This also changes what a program prints for a string **inside an array or a
  map**, where `print(["\u{7}"])` now gives `["\u{7}"]`. `print` on the string
  itself is untouched: that is the program's own output, and a program that
  means to ring a bell still rings it. Section 4.4 of the specification said
  such a string "has quotation marks and escapes" without listing which, and
  now lists them.

  The two functions that wrote these were two copies of one list, and the list
  was wrong in both. They are one function now.

  Closes #29.

## 1.3.0 (2026-08-01)

### Added

- **A string can name a character by its value.** `\u{...}` takes one to six
  hexadecimal digits and gives the character with that value, beside the six
  escapes that were already there.

  ```
  print("\u{41}")           // A
  print("\u{1F600}")        // an emoji
  print(len("\u{1F600}"))   // 1, because len counts characters
  ```

  Nothing below the lexer changed. Strings were already UTF-8 and every builtin
  that measures a string already counted characters, so the escape is a way to
  write a character down and not a new kind of value. `miru fmt` writes the
  character rather than the escape, in the same way it writes `1.5` for `1.50`.

  A value that is not a character is refused, which covers a value above
  `10FFFF` and a surrogate from `D800` to `DFFF`. Six digits is the limit on
  the source text, and it is what keeps the escape from running past the end of
  a `u32` while it reads: without it, `"\u{FFFFFFFFFFFF}"` stopped the process
  in a debug build and would have given some other character in a release one.

  Closes #3.

### Changed

- **An error suggests the name you meant.** Four messages now offer the nearest
  name back when a program misspells one:

  ```
  $ miru -e 'prnt("abc")'
  miru: error (line 1, column 1): undefined variable 'prnt'. Did you mean 'print'?
      prnt("abc")
      ^^^^
  ```

  The other three are `cannot assign to undefined variable`, `no field`, and
  `an error has no field`. Each searches a different set: the names in scope,
  that map's own keys, and the five fields of an error.

  At most one name, and only when it is close. A message that guesses wildly is
  worse than one that does not guess, so `xyzzy` gets nothing, and neither does
  `lenght`, which is three edits from `len` because the builtin is not called
  `length`.

  The distance counts a swap of two neighbouring letters as one edit rather
  than two. Plain Levenshtein was measured against the real builtin list first
  and had nothing to say about `pirnt`, `puhs`, `tpye`, `kesy`, `exti`,
  `spilt`, or `jion`, which are the most ordinary typing mistakes there are.
  Against the five field names of an error it was worse than silent: it
  answered `flie` with `line` where counting the swap gives `file`.

  Assigning to a builtin gets no suggestion. `print = 1` is refused because
  assignment does not introduce a name, not because `print` is misspelled, and
  `eprint` is one edit away.

  Section 3.1 of the stability guarantee is what permits this: the shape of an
  error report is fixed and the words are not. The suggestion is part of the
  message rather than a new line in the report.

  Closes #11.

## 1.2.0 (2026-07-31)

### Added

- **A map can lose a key.** `remove(m, k)` takes the key out and gives back the
  value it held, or `nil` when the map had no such key.

  This closes a hole rather than adding a convenience. A map could gain a key
  and never lose one, and the natural guess failed quietly:

  ```
  let m = {"a": 1}
  m["a"] = nil
  print(len(m))        // 1, not 0
  print(has(m, "a"))   // true
  ```

  Assigning `nil` stores `nil`; the key stays, `len` still counts it, and `keys`
  still lists it. Arrays have had `pop` since v0.2 and maps had nothing, so a
  program that built a map from a file could not filter one without rebuilding
  it by hand.

  An absent key gives `nil` rather than an error, which is how reading one
  already behaves, so "remove it if it is there" is one call. The cost is that a
  key holding `nil` and a key that is not there give the same answer; `has`
  before the removal is what tells them apart, and section 8.6 of the
  specification says so.

- **A program can write to the error stream and choose its exit code.**
  `eprint(...)` is `print` to the other stream. `exit(n)` stops the program with
  a code from 0 to 255.

  ```
  fn check(n) {
    if n < 0 {
      eprint("n must not be negative")
      exit(2)
    }
    return n
  }
  ```

  Until now a script that found a problem could print a complaint into the
  middle of the output its caller was parsing, or raise an error and say nothing
  else. It could signal failure one way: by failing. For a language that gained
  files and a command line in 1.1, that was the next thing to hit.

  `eprint` is deliberately identical to `print` in every way except the stream,
  so there is one rule rather than two.

  **`try` cannot catch an `exit`.** The program has stopped, and catching one
  would let it run on with a code its caller will be told about but which no
  longer describes what happened. That makes two things `try` cannot catch,
  beside the call depth limit. A refused code never stops anything, so
  `try exit(999)` stays an ordinary catchable error.

  0 to 255 because that is what a process may return. 256 is not a smaller
  number to an operating system, it is zero, and a program reporting success
  because it asked for 256 is the worst answer available.

  Both work in the browser playground rather than refusing. A page has no
  process to end, but it can report what a program asked for, which is an honest
  answer unlike reading a file.

### Fixed

- **Output is no longer lost when a program fails.** `run_source_from` ended
  with `?`, so the error path returned without flushing and a program that
  printed and then failed lost what it had printed.

  This is the same class 1.1 closed for an abort, still open on a different
  path, and it was reachable long before this release. `exit` made it matter
  more, since an exit always leaves the dispatch loop as an error.

### Changed

- Three comments quoting the number of builtins now say which builtins they
  count. There is no longer a single such number: 37 take a `BuiltinFn`, 41
  reach the caught-error guard, and 44 exist. A test holds all three, because
  two correct comments were nearly "corrected" into wrong ones.

## 1.1.0 (2026-07-30)

### Added

- `miru -e PROGRAM`, and its long form `miru --eval PROGRAM`, run a program
  given on the command line. No file is necessary.

  ```
  $ miru -e 'print(6 * 7)'
  42
  ```

  An error reports the same way it does for a file, with the source line and the
  mark below it, but it names no file, because there is none. A program given
  this way cannot use `import`: there is no directory to resolve a module
  against, and the existing error says so.

  Thanks to @tomatotomata for the first contribution to this project.

- **Files and the command line.** Four builtins, which together are what turn a
  program into a script:

  ```
  let names = args()
  if file_exists(names[0]) {
    write_file("out.txt", upper(read_file(names[0])))
  }
  ```

  `read_file(path)` gives a file as a string. `write_file(path, text)` writes
  one, replacing what was there. `file_exists(path)` says whether one is there.
  `args()` gives the arguments the program was given, without its own path.

  **A path is resolved against the working directory**, not against the script.
  `import` does the opposite, and the difference is deliberate: a module is part
  of the program and travels with it, while a data file belongs to whoever runs
  the program. Section 8.2 of the specification states both rules together.

  Everything after the file path on the command line now belongs to the program,
  including anything shaped like an option, so `miru run tool.miru --verbose`
  hands `--verbose` to the program. Invocations that were errors before now
  work; none that worked has changed.

  **The capability is absent by default.** Reading and writing refuse unless the
  host supplies a file system, which only the `miru` program does. The browser
  playground refuses with a sentence rather than a platform error, and a Rust
  embedder gets nothing until it asks. `file_exists` and `args` answer `false`
  and `[]` rather than refusing, because those are the honest answers where
  there is no file system and no command line.

- **Reading a map no longer copies the key.** `m["k"]` allocated a `String` and
  dropped it a line later; `BTreeMap` keyed by `String` accepts a `&str`. This
  is recorded as a simplification and **not** as a speed-up, because on the
  machine it was measured on the benchmark harness cannot resolve a change this
  size. `docs/architecture.md` has the numbers.

- **`AGENTS.md`**, for contributors working with an AI agent. It records the
  traps this project has actually fallen into rather than general advice: the
  verification gate and why the WebAssembly half of it is not optional, which
  files are generated, which numbers are pinned by tests, what the stability
  guarantee forbids, and how to tell a real benchmark result from a machine
  having a bad minute. `CLAUDE.md` points at it rather than repeating it.

  It also asks that commits be authored by the contributor rather than the
  agent or its vendor. A commit is a claim that somebody read the change and
  will answer for it later, and an agent cannot make that claim.

- **The README's numbers are pinned by a test.** The line counts, the file
  count, the playground's size, and the test badge are all facts about the tree
  that were maintained by hand, and all of them drifted repeatedly. They are now
  computed and checked, so the README cannot quietly disagree with the
  repository it describes.

- **The size of a `Value` is pinned** by an assertion. The virtual machine's
  stack is a `Vec<Value>`, so that figure is the unit of most of the copying the
  engine does, and nothing was watching it.

- **A release takes its notes from this file.** The release workflow asked
  GitHub to generate them, which produces a list of merged pull requests. There
  were none when 1.0.1 shipped, so the body read "There were no pull requests
  associated with the commits included in this release" while the entry written
  for that version sat here unused, and it was pasted in by hand.

  The section for the tag being built is now the body of the draft. A version
  with no section here falls back to the generated notes rather than publishing
  an empty release.

### Fixed

- **Deeply nested source no longer aborts the process.** `[[[[ ... ]]]]`, a long
  `1 + 1 + 1 ...`, `a[0][0][0] ...`, nested `if` blocks, and every other way of
  nesting overflowed the Rust stack and killed the process outright:

  ```
  thread 'main' has overflowed its stack
  fatal runtime error: stack overflow, aborting
  ```

  No message, no line, no caret, and nothing `try` could catch. `miru fmt` and
  `miru disasm` did the same, so formatting a file was enough to trigger it.

  The parser now refuses past a limit and reports it the way any other syntax
  error is reported, with a line and a column. Both limits are in the
  specification, section 9.

  Two separate things had to be counted, and neither implies the other. Nesting
  such as `[[[ ... ]]]` makes the parser call itself, and overflows on the way
  down before a tree exists to measure. A chain such as `1 + 1 + 1 ...` is one
  frame and one loop however long it runs, and leaves behind a tree as tall as
  the chain is long, which then overflows the compiler, the formatter, or the
  code that releases it. Expressions carry their height for the second case,
  and the limit is applied as each level is added: a tree too tall to walk was
  also too tall to release, so rejecting it after building it aborted in the
  destructor instead.

  **The two get different numbers, because they cost different amounts of
  stack.** Nesting is limited to 1000 and one expression to 10000. A level of
  nesting spends a parser frame; a term in a chain spends none at parse time and
  shows up only in the later passes, whose frames are much smaller. Both figures
  were measured, from below against what 1.0 managed on the smallest stack it
  ever ran on, and from above against what the passes survive on the smallest
  stack that ships. A chain past its limit says `the expression is too long`
  rather than `the program is nested too deeply`, because nothing in
  `1 + 1 + 1 ...` is nested inside anything.

  This is the same class of defect 1.0 closed for values, where `push(a, a)`
  followed by `a == a` aborted. That fix guarded comparing and printing. The
  parser was never checked.

- **Releasing a long chain of values no longer aborts the process.** Nothing
  bounds how deeply a value nests, because a loop builds one a link at a time:

  ```
  let a = []
  let i = 0
  while i < 60000 { a = [a]  i = i + 1 }
  print("built it")     // printed
  a = 0                 // aborted here, in the destructor
  ```

  It happened at the assignment that dropped the last reference, or at the end
  of the program, where it also lost whatever was still buffered on standard
  output. Nothing could catch it, because by then the program had finished.

  Inspecting such a value was already guarded, so the language would let a
  program build a value it then refused to look at, and died on releasing it.

  Releasing is iterative now: the children go on a list rather than on the
  stack. An array chain of two million releases where thirty thousand used to
  abort.

  Three kinds of chain, not one. Arrays and maps were expected. **Closures** were
  not: a closure holds its captures, a capture can hold a closure, and rebinding
  one in a loop builds a chain the same way. That one was found by auditing for
  the class rather than by fixing the instance.

  A value that contains itself is unchanged. It is a cycle, so nothing is
  released, which is what 1.0 promised.

- **`tests/never_aborts.rs`** generates programs and requires that none of them
  kills the process. Every instance of this defect so far was found by a person
  reasoning about the code, and each time the reasoning stopped one instance
  short of the class. An error is a pass; only death by signal, a panic, or an
  exit code that is neither 0 nor 1 fails.

### Changed

- **The interpreter chooses its own stack.** `miru` runs its work on a thread of
  64 MiB, and the WebAssembly build links a shadow stack of 16 MiB.

  How deeply a program may nest depends on how much stack the interpreter has,
  and that was whatever the machine handed out: 8 MiB on a main thread, 2 MiB on
  a spawned one, and `ulimit -s` moving both. The first nesting limit was
  measured against the tightest of those and came out at 64, which refused
  programs 1.0 accepted and so broke section 2.1 of the stability guarantee.

  Measured against a stack the project controls, nesting is limited to 1000 and
  the length of one expression to 10000.

  Both clear what 1.0 did, which is the test that matters rather than whether
  they clear an abort. 1.0 had no limit and simply ran until the stack ran out,
  and on the 1 MiB shadow stack the playground had, the smallest any 1.0 build
  had, its release binary reached 917 levels of nesting and a sum of 4959 terms.

  One case is narrower than 1.0 and is worth stating rather than leaving to be
  found. A sum of more than about 10000 terms is now a syntax error. 1.0 reached
  40255 of them on an 8 MiB main thread and nothing near that in a browser, so
  such a program ran on one build and stopped the process on another.

  An explicit thread stack is mapped rather than grown from the process stack,
  so `ulimit -s` no longer reaches it: a value 100000 deep survives under
  `ulimit -s 512`, where it aborted before.

  **If you use `miruscriptx` as a Rust library**, `run_source` uses the stack of
  the thread that calls it, which does not support these limits by default.
  Section 3.3 of the stability guarantee is new and says what to do about it.

- Corrected the line counts and the test count in the README. Both had drifted
  when `-e` was added.

## 1.0.1 (2026-07-29)

### Fixed

- The release workflow builds the Intel macOS binary on an Apple Silicon runner.
  It was pinned to GitHub's `macos-13` image, which has been retired: the job sat
  queued with no runner assigned while every other platform finished in under two
  minutes. Intel Mac runners are being withdrawn generally, so this builds
  x86-64 from Apple Silicon, which Apple's toolchain supports directly.

**No change to the language or the package.** This release touches only
`.github/workflows/release.yml`, which the crate's `exclude` list keeps out of
the published package, so the contents of 1.0.1 and 1.0 are identical. 1.0.1 is
the first published version because the fix had to land before any release could
be built at all.

## 1.0 (2026-07-29)

The first stable release. From here, [docs/stability.md](docs/stability.md) says
what will not change.

### Added

- **[A specification](docs/specification.md)**, in ASD-STE100 Simplified
  Technical English. It defines the lexical structure, the grammar and
  precedence, the values, the semantics, errors, modules, all 37 builtins, the
  limits, and the CLI. It states what was previously true only because the
  implementation said so: evaluation order, numeric promotion, overflow,
  truthiness, scoping, and capture.

- **[A stability guarantee](docs/stability.md)**. A program that is correct with
  1.0 stays correct with every later 1.x. The document is explicit about what is
  *not* covered: the bytecode, opcode numbering, the Rust API, `miru disasm`
  output, speed, the wording of any error message, and the nesting limit.

- **Prebuilt binaries** for Linux and macOS on x86-64 and arm64, and Windows on
  x86-64, attached to each release with a `SHA256SUMS` file.

- **An install script**:

  ```
  curl -fsSL https://raw.githubusercontent.com/stiven-gjekaj/miruscriptx/main/scripts/install.sh | sh
  ```

  It verifies the download against the published checksum and refuses to install
  if it does not match, or if the platform has no build.

- **The crate on crates.io**, installable with `cargo install miruscriptx`.

### Changed

- **A `let` at the top level now shadows a builtin instead of replacing it.**
  Previously `let print = 1` wrote over the builtin's slot, and builtin slots
  are shared by every module, so one file could break `print` inside a module it
  imported.

- **An assignment never introduces a name.** `print = 1` is now `cannot assign
  to undefined variable 'print'`, which is what assigning to any other
  undeclared name already did. Use `let` to introduce a name.

- Comparing two different values that each contain themselves raises `value is
  nested too deeply to compare` rather than answering. There is no answer.

- The runtime message `unhandled failure:` is now `unhandled error:`, and `a
  failure has no field` is now `an error has no field`. The language uses one
  word for one thing.

### Fixed

- **`filter` no longer reads a caught error as true.** It tested its callback's
  result with a plain truthiness check, so an error kept every element and said
  nothing.

- **A value that contains itself no longer stops the process.** `let a = [];
  push(a, a); a == a` aborted on a Rust stack overflow: no message, no caret,
  and `try` could not catch it. Comparing now answers `true` by identity;
  printing shows `[[...]]` at the point the value returns to itself.

- **`for x in r` over a caught error** now names the original error instead of
  reporting `cannot iterate over a error`.

- **A runtime error inside an imported module** now names the module. It
  previously reported a position belonging to the module against the *importing*
  file's source, drawing a caret on an unrelated line. A caught error's `file`
  field now answers correctly for a module, as 0.9 specified but could not do.

- The playground colours `import`, `as`, and `try` as keywords.

## 0.9 (2026-07-28)

### Added

- `try`, which turns a failure into a value instead of ending the program:

  ```
  let r = try 10 / 0
  if is_error(r) {
    print("could not:", r.message)
  }
  ```

  Without `try`, a failure is fatal exactly as before, so nothing already
  written behaves differently. `try` takes the whole expression after it, so
  `try a / b` covers the division; parentheses narrow it.

  A caught failure can be caught from any call depth. The frame stack, value
  stack, pending higher-order builtins, and open upvalues all rewind to where
  the `try` began.

- A failure is a value of a new type. `type(r)` answers `"error"`, and
  `is_error(r)` is the idiomatic check. It carries five fields, read with a dot:
  `message`, `line`, `column`, `file`, and `trace`. A name outside that set is
  an error rather than `nil`.

- The call trace survives into a caught failure, so `(try f()).trace` reads
  `["in f, called from line 2"]`. Knowing that something failed is much less
  useful than knowing where it came from.

- Assignment through a field: `m.a = 1`. A field that is not there is created,
  which is what `m["a"] = 1` has always done, and the opposite of what reading
  one does. This closes the only entry in Known limitations, which is now empty.

- `examples/recover.miru`, a program that survives a failure mid-loop, and a
  wiki lesson on handling failure.

### Changed

- Using a caught failure as an ordinary value stops the program. It may be
  assigned, asked its type, checked with `is_error`, and have its fields read;
  arithmetic, comparison, indexing, calling, passing it to any other builtin, or
  testing it in a condition all report `unhandled failure: <what went wrong>` at
  the line that misused it.

  A failure is deliberately not falsy. `if r { .. }` cannot mean "if it worked",
  because a successful `0`, `false`, `nil`, or `""` would be indistinguishable
  from a failure.

- Exceeding the call depth limit cannot be caught. Runaway recursion is a bug
  rather than a condition to recover from.

- `MiruError` gained a `fatal` flag, which marks the errors `try` may not catch.

### Fixed

- The playground colours `import`, `as`, and `try` as keywords. The first two
  have shown as ordinary text since 0.8: the list was maintained by hand, and
  nothing failed when it fell behind.

## 0.8 (2026-07-27)

### Added

- Modules. `import "./prices.miru" as prices` runs that file and binds
  everything it defines under `prices`:

  ```
  import "./prices.miru" as prices

  print(prices.with_tax(1300))   // 1404
  ```

  The path is relative to the file that names it, not to the working directory.
  Every name defined at the top level of a module is reachable through the
  alias; there is no `export` keyword, and so no way for a module to keep a
  helper to itself.

  A file runs the first time it is imported and not again. The cache is keyed by
  canonical path, so `./m.miru` and `./sub/../m.miru` are one file, and a
  diamond of imports runs the shared file once. An import cycle is reported as
  the chain of files that formed it rather than recursing until the stack gives
  out. An import is only valid at the top level of a file.

  `import` compiles to no bytecode. Imports are resolved before the file that
  names them compiles, so a module's exports are an ordinary map in an ordinary
  global by the time anything reads them.

- Field access with `.`, and a `GetField` opcode behind it. `m.a` reads a map's
  entry the way `m["a"]` does, and differs on a name that is not there: `m.nope`
  is an error, where `m["nope"]` is `nil`. Assignment through a field
  (`m.a = 1`) is not part of this release; `m["a"] = 1` does that job.

- An error raised inside an imported file names that file:

  ```
  error (./prices.miru, line 4, column 12): undefined variable 'rate'
  ```

  `MiruError` carries an optional file, set as the error leaves the module it
  came from, innermost first. Nothing is underlined in that case, because the
  source in hand belongs to a different file.

- `examples/shop.miru` and `examples/prices.miru`, a pair of files that work
  together, and a wiki lesson on modules.

### Changed

- Each file has its own names. `Globals` keeps a name-to-slot map per module
  over one flat slot space, so two files can both define `total` without
  colliding, while `GetGlobal` still takes a slot number and indexes a vector.
  The builtins are visible from every module.

- The playground page says that it runs one file. There is no file system in a
  browser, so `import` there reports that the program was not loaded from a
  file.

### Fixed

- A function body of more than one statement now parses inside `(` or `[`, so a
  multi-line callback can be written directly as an argument to `map` instead of
  being bound to a name first. A brace restores newline significance rather than
  merely not suppressing it, which is what the lexer was missing.

## 0.7 (2026-07-26)

### Added

- Errors underline the whole token they blame instead of pointing a caret at its
  first character, so a name is marked over its length:

  ```
  error (line 2, column 7): undefined variable 'subtotal'
      print(subtotal)
            ^^^^^^^^
  ```

  It needed no new data. `render` re-lexes the source it is already handed and
  matches a token by line and column, using the spans added in 0.6 for the
  playground's syntax highlighting, so nothing about a token's extent is carried
  through the syntax tree, the compiler, or the bytecode's position table. A
  source that does not lex, and an error at end of input, both fall back to a
  single caret.

### Changed

- Recursion has one limit instead of two. A function called by `map`, `filter`,
  or `reduce` used to run on a nested bytecode loop, a real Rust call per level,
  so recursion through a builtin failed at 64 levels while direct recursion had
  10,000. The higher-order builtins now suspend and let the single dispatch loop
  make their calls, so a callback costs an ordinary heap frame. Five hundred
  levels deep through `map` works; two hundred failed before.

  This is what the change bought. It did not make anything faster, which is what
  it was built for: `map` with a closure went from 128.4 to 117.1 nanoseconds
  per element, and with a builtin callback it got worse, 84.6 to 107.4. The
  nested call the work aimed at removing was never the dominant cost. Kept for
  the limit rather than the speed; `benches/vm.rs` has the numbers.

- `HostFn`, the signature of a higher-order builtin, no longer receives the
  virtual machine and returns a task rather than a value. `Vm::call_value` is
  gone. Both were public, and neither had a caller outside the crate.

### Fixed

- A callback that is an ordinary builtin, as in `map(xs, abs)`, no longer takes
  the general suspend-and-resume path, which had made it about 43% slower. It is
  driven straight through instead, leaving it about 27% slower than before this
  release rather than 43%.

### Known limitations

- A function body of more than one statement does not parse inside `(` or `[`,
  so a multi-line callback written directly as an argument to `map` is rejected.
  Binding it to a name first works. Recorded in `docs/milestones.md` with the
  mechanism and where the fix goes.

## 0.6 (2026-07-25)

### Added

- Call stack traces on runtime errors. An error inside a call reports the path
  of calls that reached it, innermost first, beneath the caret:

  ```
  error (line 2, column 12): cannot multiply a nil and a int
        return n * 2
                 ^
    in double, called from line 7
    in total, called from line 11
  ```

  A very deep trace is shortened in the middle when rendered, never when
  captured, so runaway recursion reports its error in fourteen lines rather than
  ten thousand and two.
- A [playground](https://stiven-gjekaj.github.io/MiruScriptX/) that runs the
  language in a browser, built to WebAssembly from the same lexer, compiler, and
  virtual machine as the `miru` command. It has an editor with syntax
  highlighting, the bundled example programs, a Format button, and a tab showing
  the bytecode a program compiles to. Published by its own workflow, separate
  from CI so a failed deploy is not reported as a broken language.
- `Lexer::tokenize_with_spans`, which records where every token and comment sits.
  A span cannot be recovered from a token afterwards, because a token's value
  does not determine its source text.
- `Globals::contains`, a membership test that does not create a slot.
- `ConstantLong`, `GetLocalLong`, and `SetLocalLong`.

### Changed

- Every one-byte operand limit is retired. A file may hold more than 256
  functions, a chunk more than 256 distinct constants, a function more than 256
  locals, and a literal more than 255 elements or entries. Cold instructions
  were widened outright; `Constant`, `GetLocal`, and `SetLocal` kept their short
  encoding and gained wide twins the compiler emits only when an index does not
  fit, so an ordinary program emits exactly the bytecode it did before.
- Every compiler error carries a position. Five did not, two of which reported
  no line either and rendered as a bare `error:` with nothing to point at.
- Finding an existing constant in the pool is a hash lookup rather than a linear
  scan. The scan had been bounded by the 256-constant cap; raising the cap took
  the bound with it and made compilation quadratic. 20,000 distinct constants
  went from 257 ms to 27 ms.
- `rustyline` is a non-wasm dependency. It is used only by the REPL, which
  belongs to the binary, so the library now compiles for
  `wasm32-unknown-unknown` unchanged.
- CI builds the WebAssembly target and lints and tests the whole workspace.

### Removed

- `Value::same_constant`, superseded by a `ConstantKey` hash in `src/chunk.rs`.
  Two definitions of when two constants are the same is how they come to
  disagree.

## 0.5 (2026-07-24)

### Added

- `miru disasm <file>` prints the bytecode a program compiles to, walking into
  nested functions, with each instruction's source line and the value behind
  each constant index.
- `tests/golden.rs`, a corpus pairing programs with the exact outcome each must
  produce, values and errors alike, down to the line and column a caret points
  at. Expectations are literals rather than regenerated, so a test cannot
  quietly absorb a change in behavior.
- A limit on call depth, as two separate caps because deep recursion can exhaust
  two different resources: 10,000 heap call frames, and 64 levels of calls made
  from inside a builtin, which run on nested bytecode loops that cost real
  machine stack.
- `BinaryConst`, an instruction carrying a constant right operand, and a
  `constants` benchmark workload for the folding pass that had no coverage.

### Changed

- The virtual machine is now the only engine. `src/interpreter.rs` and
  `src/environment.rs` are gone, and `Value` carries one function
  representation rather than two. `run --vm` is still accepted, so a command
  written against v0.4 keeps working, but it selects the only engine there is.
- Globals resolve to a slot at compile time in a table shared by the compiler
  and the VM, replacing a hash lookup by name on every access.
- Constant expressions are folded at compile time. A fold that fails is
  abandoned rather than reported, so a runtime error keeps its position.
- Performance, with every change measured against a baseline taken immediately
  before it. Relative to the start of v0.5: loop and global workloads about
  4.4x faster, strings 2.6x, arrays 2.4x, recursive `fib` 1.7x, maps 1.4x. The
  higher-order workload did not move, because its cost is in the builtin
  bridge, which none of this touched.
- The dependency badge reads `2 (57), 1 dev`, recounted from the resolved tree.
  It said 66 through v0.4. The direct dependencies are unchanged, rustyline at
  runtime and criterion for benchmarks; running a MiruScriptX program still
  pulls in only rustyline and its 15 crates.

### Fixed

- A program could fail to compile with "too many constants in one chunk" for
  wanting the *same* literal too often. The pool is capped at 256 by its
  one-byte operand, and each occurrence took a slot, so a three-hundred-line
  program that added 1 to a counter on each line failed at line 257. Entries are
  now reused, and the cap counts distinct values.
- `5[0]` put its caret under the index rather than under the unindexable target.
  Found by freezing behavior into golden tests before removing the engine that
  had it right.
- A runtime error inside a session left its call frame behind, and the next
  program pushed onto the abandoned stack and resumed into it. A failed program
  now returns with the value stack, frame stack, and open upvalues empty.

## 0.4 (2026-07-24)

### Added

- A bytecode compiler and a stack-based virtual machine, a second execution
  engine covering the whole language: globals and locals with block scoping, all
  control flow and loops, functions and calls, closures with upvalues, arrays,
  maps, indexing, and every builtin.
- `miru run --vm` selects the VM. The tree-walking interpreter remains the
  default while the VM is validated.
- Differential testing across the two engines: the same programs run on both and
  must agree on values, on error messages and their line and column, and on
  printed output, including every example program run through the binary.
- criterion benchmarks comparing the engines (`cargo bench`). The VM runs
  recursive `fib` about 3x faster, tight loops about 1.5x, and closure-heavy
  code about 1.8x.

### Changed

- Arithmetic, comparison, and indexing rules moved into a shared `ops` module,
  and the higher-order builtins now reach the running engine through a `Caller`
  trait, so both engines share one implementation of each.
- The dependency badge now reads `2 (66), 1 dev`: criterion is counted even
  though it is a dev-dependency. Running a MiruScriptX program still pulls in
  only rustyline and its 15 crates.

## 0.3 (2026-07-23)

### Added

- Higher-order builtins `map`, `filter`, and `reduce`, backed by an
  interpreter-aware builtin kind so a builtin can call a user-defined function,
  a closure, or another builtin.
- `miru fmt`, a source formatter that reprints a program in one canonical style,
  preserving comments and single blank lines. It prints to standard output by
  default and rewrites the file in place with `-w` / `--write`.
- REPL history and line editing via rustyline, persisted to `~/.miru_history`
  across sessions, with arrow-key recall and Ctrl-C / Ctrl-D handling.
- A `transform.miru` example showing `map`, `filter`, and `reduce`.

### Changed

- MiruScriptX now has one external dependency (rustyline, for REPL history). The
  earlier zero-dependency claim is retired in favor of a dependency count in the
  README.

## 0.2 (2026-07-23)

### Added

- Maps and dictionaries: `{"key": value}` literals, reading and writing by key
  (a missing key reads as `nil`), with deterministic sorted-key ordering.
- Map builtins `keys`, `values`, and `has`; `len` now works on maps too.
- `break` and `continue` for `while` and `for` loops, rejected at parse time
  when used outside a loop.
- String builtins: `upper`, `lower`, `trim`, `replace`, `split`, `join`,
  `contains`, and `find`.
- Array builtins: `pop`, `index_of`, `slice`, `sort`, and `reverse`.
- Math and conversion builtins: `abs`, `min`, `max`, `floor`, `ceil`, `round`,
  `sqrt`, `pow`, `int`, and `float`.
- `input` for reading a line of input, backed by a testable input channel that
  mirrors the existing output trait.
- Error messages now carry a column and draw a caret under the offending token,
  for both syntax and runtime errors.
- Community and project documentation (contributing, code of conduct, security,
  terms, support, code owners, and issue and pull request templates), a restyled
  README with a project logo and badges, and branded headers across the docs.
- New `contacts.miru` and `greeter.miru` examples, and Maps and Errors lessons in
  the wiki.

## 0.1 (2026-07-22)

### Added

- Lexer, Pratt parser, and a tree-walking interpreter with zero dependencies.
- Integers, floats, booleans, strings, arrays, functions, closures, and nil.
- `let` bindings and reassignment; `if` / `else if` / `else`, `while`, and
  `for ... in`.
- Arithmetic with integer and float promotion, comparisons, and short-circuit
  logic.
- Array literals, indexing, and index assignment.
- Builtins `print`, `len`, `push`, `str`, `type`, and `range`.
- A command line runner (`miru run file.miru`) and an interactive REPL.
- Example programs, a test suite, a guided wiki, a single-page reference, and a
  CI workflow.
