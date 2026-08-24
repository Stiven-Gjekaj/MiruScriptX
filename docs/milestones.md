<div align="center">
  <a href="../README.md"><img src="../assets/Miru.png" alt="MiruScriptX" height="44"></a>
</div>

# Milestones and roadmap

This is where MiruScriptX is today and where it is headed. It is kept out of the
README on purpose, so the front page stays short.

## v0.1: a working core

The first milestone is a small but genuinely usable language, built end to end:

- Lexer with line tracking, comments, and semicolon-free statements.
- Recursive-descent parser with a Pratt expression parser.
- Tree-walking interpreter with:
  - integers, floats, booleans, strings, arrays, functions, and nil;
  - arithmetic with integer and float promotion, comparisons, and
    short-circuiting logical operators;
  - `let` bindings and reassignment;
  - `if` / `else if` / `else`, `while`, and `for ... in` control flow;
  - first-class functions and closures with `return`;
  - array literals, indexing, and index assignment.
- Builtins: `print`, `len`, `push`, `str`, `type`, `range`.
- A command line runner (`miru run file.miru`) and an interactive REPL.
- Example programs, a unit and integration test suite, and this documentation.

## v0.2: maps, loop control, a bigger standard library, and better errors

- Maps / dictionaries: `{"key": value}` literals, reading and writing by key
  (a missing key reads as `nil`), with deterministic sorted-key ordering.
- Map builtins `keys`, `values`, and `has`, and `len` extended to maps.
- `break` and `continue` in `while` and `for` loops, checked at parse time so
  using them outside a loop is caught early.
- String builtins: `upper`, `lower`, `trim`, `replace`, `split`, `join`,
  `contains`, and `find`.
- Array builtins: `pop`, `index_of`, `slice`, `sort`, and `reverse`.
- Math and conversion builtins: `abs`, `min`, `max`, `floor`, `ceil`, `round`,
  `sqrt`, `pow`, `int`, and `float`.
- `input` for reading a line of input, through a testable input channel that
  mirrors the existing output trait.
- Error messages with a line, a column, and a caret under the offending token,
  for both syntax and runtime errors.

Documentation and project infrastructure landed alongside this milestone: a
guided wiki, a single-page reference, an architecture guide, community docs
(contributing, code of conduct, security, support, terms), issue and pull
request templates, and a branded README with a project logo.

## v0.3: tooling, richer functions, and a first dependency

- REPL history and line editing, backed by rustyline and persisted to
  `~/.miru_history` between sessions, with arrow-key recall. This is the
  project's first external dependency, so the earlier zero-dependency claim is
  retired in favor of an honest dependency count.
- `miru fmt`, a source formatter that reprints a program in one canonical style
  (two-space indentation, minimal parentheses, inline literals), preserving
  comments and single blank lines. It prints to standard output by default and
  rewrites the file in place with `-w`.
- Higher-order builtins `map`, `filter`, and `reduce`, which required an
  interpreter-aware builtin kind so a builtin can call back into a user-defined
  function, a closure, or another builtin.

## v0.4: performance, with two engines side by side

- A bytecode compiler (`src/compiler.rs`) and a stack-based virtual machine
  (`src/vm.rs`) covering the whole language: globals and locals, all control
  flow and loops, functions, closures with upvalues, arrays, maps, indexing, and
  every builtin.
- Both engines run side by side. The tree walker stays the default; the VM is
  opt in with `miru run --vm`. Keeping both makes *differential testing*
  possible: the same program runs on each engine and must produce the same
  value, the same error at the same line and column, and the same output.
- Shared foundations so agreement is structural, not accidental: one value
  model, one `ops` module for arithmetic and indexing, and one builtin path
  through the `Caller` trait.
- criterion benchmarks comparing the engines. The VM runs recursive `fib` about
  3x faster, tight loops about 1.5x, and closure-heavy code about 1.8x.

## v0.5: one engine, and optimization

- The tree walker is retired. The VM is the only engine, `src/interpreter.rs`
  and `src/environment.rs` are gone, and `Value` has one function
  representation instead of two. `run --vm` is still accepted so a command
  written against v0.4 does not break, but it selects the only engine there is.
- Behavior was frozen into `tests/golden.rs` before any of that was removed: a
  corpus pairing each program with the exact outcome it must produce, written
  as literals so a test cannot absorb a change silently. Freezing first found a
  real bug, where `5[0]` put the caret under the index rather than the target.
  Deleting the differential tests was then shown lossless by diffing the source
  strings of both suites, which turned up eighteen uncovered cases.
- `miru disasm` prints the bytecode for a program, nested functions and all.
- Optimization, each change measured against a baseline taken immediately
  before it: globals resolved to slots at compile time, constant folding, an
  integer fast path for binary operators, an unchecked opcode decode, the
  running chunk derived once per frame instead of once per instruction, and a
  constant right operand folded into the operator. Loop and global workloads
  came down by a factor of about 4.4, strings 2.6, arrays 2.4, `fib` 1.7.
- Constant pool entries are now reused. The pool is capped at 256 by its
  one-byte operand, and every *occurrence* of a literal used to take a slot, so
  a three-hundred-line program that added 1 to a counter failed to compile.
- The benchmark harness documents its own noise floor. A public function that
  no benchmark calls measures as a 3.9% improvement at p = 0.00, because a
  rebuild moves where the dispatch loop lands; anything under five percent from
  this harness is unmeasured rather than small.
- Two recursion limits, since heap frames and nested host calls run out of
  different resources: 10,000 call frames, and 64 levels of calls made from
  inside a builtin.

## v0.6: better errors, honest limits, and a playground

- Call stack traces on runtime errors. An error inside a call now reports how it
  was reached, not just where it broke:

  ```
  error (line 2, column 12): cannot multiply a nil and a int
        return n * 2
                 ^
    in double, called from line 7
    in total, called from line 11
  ```

  Both hazards this was expected to have turned out to be real. A frame's saved
  instruction pointer is where it *resumes*, one instruction past the call, so
  the trace would have named the line after every call. And the frames are torn
  down before the error reaches whoever renders it, so the capture had to happen
  inside the dispatch loop while they were still standing, with a guard that
  keeps the innermost capture when a builtin such as `map` is in the path.
  Runaway recursion went from 10,002 lines of output to 14.

- Every one-byte operand limit retired. A file may hold more than 256 functions,
  a chunk more than 256 distinct constants, a function more than 256 locals, and
  a literal more than 255 elements or entries.

  Only the first was a real defect, but they were fixed together because they
  are one shape. Cold instructions were widened outright; the three hottest kept
  their short encoding and gained `ConstantLong`, `GetLocalLong`, and
  `SetLocalLong`, emitted only when an index does not fit, so an ordinary
  program emits exactly the bytecode it did before. Two operands widened for a
  different reason: `Closure`'s per-upvalue index and `ForNext`'s slot both hold
  a local slot, and crossing those widths would have captured the wrong variable
  rather than failing to compile.

  Raising the constant cap made compilation quadratic, because the pool's linear
  scan had been justified by that cap bounding it. A hash index took 20,000
  distinct constants from 257 ms back to 27 ms.

- Every compiler error carries a position. Checking the claim that one error was
  missing a column turned up five, two of which reported no line either.

- A WebAssembly build and a [playground](https://stiven-gjekaj.github.io/MiruScriptX/).
  The library needed one line of `Cargo.toml` to compile for
  `wasm32-unknown-unknown`, which is the evidence that this was packaging rather
  than porting: the compiler and VM are computation over a string, with no
  filesystem, process, time, or thread use.

  The page has an editor, the example programs, a Format button, and a tab
  showing the bytecode. Errors cross into the browser as rendered text, so the
  caret and the call trace are the same ones the terminal prints. Syntax
  highlighting runs the real lexer rather than a second grammar in JavaScript,
  which is what `Lexer::tokenize_with_spans` is for: a token's value does not
  determine its source text, so spans have to be recorded rather than
  reconstructed.

  It lives in its own crate. `wasm-bindgen` brings 12 crates, none of which are
  involved in running a `.miru` file.

## The road to 1.0

Four milestones, all of them now behind. v0.7 finished the engine work v0.5
measured but could not reach. v0.8 and v0.9 added the two things that separate a
script runner from a language you could build something in: a way to split a
program across files, and a way to survive an error. v1.0 was the promise, the
packaging, and the specification rather than more language, and it is done.

The road ends here. 1.1 added builtins under the guarantee in
[stability.md](stability.md) rather than another milestone on this list, because
the list was about reaching a language you could depend on and that has
happened. Everything after 1.0 is recorded under its version below and in
[CHANGELOG.md](../CHANGELOG.md).

Two features are deliberately **not** on this road. User-defined types stay out:
maps already serve as records, and Lua and early JavaScript both reached
maturity without them. Static typing stays out: it would be a different
language, not a later version of this one.

## v0.7: the builtin bridge, and errors that underline

Shipped. Errors underline the token they blame, there is one call depth limit
instead of two, and the builtin bridge is gone. The speed the milestone was
named for did not arrive, which is the interesting part.

- **Errors underline rather than point.** `undefined variable 'subtotal'` marks
  all eight characters instead of the first. It needed no new data: `render`
  re-lexes the source it is already handed and matches a token by line and
  column, using the spans v0.6 added for the playground's highlighting.

- **One call depth limit.** `MAX_HOST_CALL_DEPTH` is gone. A callback used to
  run on a nested bytecode loop, a real Rust call per level, so recursion
  through `map` died at 64 while direct recursion got 10,000. A higher-order
  builtin now suspends and lets the one dispatch loop make its calls, so a
  callback costs a heap frame like anything else. Five hundred levels deep
  through `map` is unremarkable; two hundred failed outright before.

- **The speed did not come, and the reason is worth keeping.** Best of four runs
  either side: `map` with a closure went 128.4 to 117.1 ns per element, and with
  a *builtin* callback it got worse, 84.6 to 107.4. The nested Rust call the
  whole plan aimed at removing was never the dominant cost. A state machine
  yields a step per element where the loop it replaced was a plain Rust `for`,
  and that costs more than the call did. The trampoline is kept for the limit
  fix rather than for speed, and `benches/vm.rs` carries the numbers.

- **Writing the builtins in MiruScriptX was rejected on evidence**, at 1.63x
  slower than the native `map` that already existed. The roadmap said the choice
  would be made with a benchmark in hand rather than on paper, and it was.

- **The benchmark harness turned out to be less trustworthy than documented.**
  Six runs of one unchanged binary spread thirty percent, each reporting a
  confidence interval under one percent wide. The four percent floor in
  `benches/vm.rs` was measured on the development machine and does not survive a
  shared host. One thirty percent result was believed, committed, and retracted
  an hour later. Two rules came out of it: run a comparison more than once, and
  quote a best of several.

What v0.8 inherits: the last per-element allocation in the engine. A builtin
callback still turns its arguments into a `Vec`, because that is what
`BuiltinFn` takes. Removing it means changing that signature across all
thirty-seven builtins, several of which move values out of the vector they are
handed.

## v0.8: modules

Shipped. A program can be more than one file. `import "./prices.miru" as prices`
runs that file and binds everything it defines under `prices`, and the names in
each file are that file's own.

- **The lexer opened first.** A brace now restores newline significance inside a
  group, so a multi-line function handed straight to `map` parses. That was the
  defect logged in v0.7, worked around by binding the callback to a variable,
  and it had to go before a milestone that adds syntax could be trusted. The
  `Dot` token came with it, with the float boundary pinned: `2.5` is a number
  and `1.foo` is not one.

- **`GetField` exists beside `Index` for one reason**, and it is not speed. A
  module is an ordinary map, so `math["add"]` already worked. `math.nope` is an
  error naming the field, where `math["nope"]` is `nil`, because a missing key
  reading as `nil` is what maps have always meant and changing it would break
  every program that tests a lookup. The dot is for where a typo should stop the
  program; the brackets are for where a missing key is an answer.

  The risk flagged as the milestone's largest, a wildcard arm in the formatter's
  `precedence`, turned out to be inert: ten cases printed identically with the
  arm present and absent.

- **Namespacing `Globals` cost the VM nothing, and the diff proves it.** Each
  module gets its own name-to-slot map over one flat slot space, so `GetGlobal`
  still takes a slot number and indexes a vector. The commit has no diff in
  `src/vm.rs` at all; the benchmark agreed at -1.3% on a min of four, which is
  inside this host's noise either way.

- **`import` compiles to nothing.** There is no opcode and the compiler never
  touches the file system: imports resolve in a pre-pass before the importing
  file compiles, so by the time `math.add` runs, `math` is a global holding a
  map. The parser rejects an import outside the top level of a file, because it
  is the only stage that can tell. The loader caches by canonical path, so a
  diamond runs the shared file once and `./m.miru` and `./sub/../m.miru` are one
  file. A cycle reports its chain rather than recursing until the stack gives
  out, following `MAX_CALL_DEPTH`'s precedent of turning an unbounded failure
  into an ordinary error.

- **An error names the file it is in.** `MiruError` gained an optional file,
  which the loader sets on the way out of a module, innermost first, so an error
  three files deep names the one at fault rather than the one at the top of the
  chain. When a file is set nothing is underlined, because the source in hand
  belongs to a different file and a caret on the wrong line is worse than none.

- **The playground says what it cannot do.** Of the two honest options the
  roadmap offered, a bundled virtual file system or a plain statement, it took
  the statement: the page says it runs one file, and `import` there reports that
  the program was not loaded from a file. A browser has no file system, and
  pretending otherwise would have made the playground behave differently from
  the terminal it claims to match.

What v0.9 inherits: a module cannot keep anything to itself. Every top-level
name is exported, which is deliberately the permissive rule, because an `export`
keyword can narrow it later without invalidating a program written today and the
reverse would not be true. The per-element allocation v0.7 handed on is still
there as well; nothing in v0.8 went near `BuiltinFn`.

## v0.9: failure as a value

Shipped. `try` turns a failure into a value instead of ending the program, and a
program that reads input can now survive input it did not expect.

- **Errors became values, and the error path did not change.** All forty-odd
  raise sites still return `Err(MiruError)` through the same `?`. What changed is
  what happens on the way out: if a `try` is waiting, the VM rewinds to the mark
  it recorded, pushes the failure as a value, and re-enters the dispatch loop. No
  opcode gained a comparison, and a program with no `try` in it runs the bytecode
  it ran in v0.8.

- **A handler rewinds four things**, and forgetting one leaves a VM running on
  corrupt state rather than failing: frames, the value stack, pending
  higher-order builtins, and the upvalues still pointing at slots about to
  disappear. Upvalues close first, because closing one reads a slot the next step
  throws away.

- **Using a failure is fatal, and that is the design.** A failure may be
  assigned, asked its type, checked with `is_error`, and have its fields read.
  Anything else stops the program, naming the original failure at the line that
  misused it. The usual complaint about errors as values is that an unchecked one
  flows on as data and surfaces somewhere unrelated; here it cannot.

- **The compiler found none of the places that needed changing.** Adding
  `Value::Error` compiled clean on the first attempt, because sixty wildcard
  match arms absorbed it. Two refusals were silent rather than generic: `!`
  answers for every value through `is_truthy` and `==` for every pair through
  `Value::equals`, so a failure read as `false` and as unequal to everything,
  which is indistinguishable from an ordinary value that did not match. The same
  hole sat in `if` and `while`. A test per consumer path found them; the build
  never would have.

- **A failure remembers where it came from.** `MiruError` rides inside the value
  whole rather than as a copy of its parts, and the v0.6 trace is captured before
  anything unwinds, so `(try f()).trace` reads
  `["in f, called from line 2"]`. Knowing that something failed is much less
  useful than knowing where from.

- **The call depth limit is not catchable.** Runaway recursion is a bug rather
  than a condition to handle, and a `try` that swallowed it would hide the only
  thing worth knowing.

- **Field assignment landed here too**, closing the last entry in Known
  limitations. `m.a = 1` creates the field when it is absent, which is what
  `m["a"] = 1` has always done, and the opposite of what reading does.

- **What it cost the hot path is below the harness's resolution.** The one change
  that could have taxed every program is the conditional guard. Measured against
  v0.8.23 from a worktree, best of three a side: `fib` -0.1%, `loop_sum` +1.2%,
  against a within-side spread of 5.4% and 4.7%. Quoting the 1.2% would be
  reporting noise as a finding.

What v1.0 inherits: nothing in the language. Every feature on the road has
shipped, and Known limitations is empty for the first time. What is left is the
stability guarantee, prebuilt binaries, crates.io, the written specification, and
deciding what to call this thing now that "small" no longer describes it.

## v1.0: the promise, the package, and the specification

Shipped. The road is complete. There is no eleventh milestone, because
everything the road set out to build has been built.

- **A written specification.** `docs/specification.md`, in ASD-STE100
  Simplified Technical English, because a document whose job is to be readable
  one way only should not be written in a register that rewards flourish. Ten
  sections: the lexical structure, the grammar and precedence, the values, the
  semantics, errors, modules, all 37 builtins, the limits, and the CLI.

  Every claim was run through the binary rather than read off the source. That
  discipline paid twice. It caught that **arithmetic cannot produce `inf` or
  `nan` at all**, because division by zero is an error rather than an infinity.
  But `float("nan")`, `float("inf")`, and `pow` can produce them, which makes
  the comparison rules real rather than dead text. And it caught a bad *method*: the check for
  "`else` on the next line" failed in the REPL, which evaluates each line as
  soon as it is complete, while the claim itself was true. Verification can
  fail on a true statement.

  Every limit was reached by a program instead of read from a constant. That is
  why the table says 255 call arguments and not 256: the compiler accepts 255,
  and the error at 256 is what proves where the edge is.

- **A stability guarantee.** `docs/stability.md`. The line is **shape, not
  detail**. The shape of an error report is promised and the words in it are
  not, so the document says outright not to compare a message against a fixed
  string. The nesting limit of 256 and the `[...]` truncation mark are named as
  explicitly unstable, because both were chosen during this milestone and
  nothing measured either.

- **Four defects closed first**, because a 1.0 cannot promise stability over
  behaviour that is wrong. All four surfaced from writing the specification
  rather than from any test: `filter` read a caught error as true and silently
  kept every element; a value containing itself aborted the process on a Rust
  stack overflow; `for x in r` on a caught error reported the type rather than
  the failure; and a runtime error inside an imported module drew its caret on
  the *importing* file's source, marking innocent code.

- **One rule for names, replacing two.** `let print = 1` used to write over the
  builtin's slot, and builtin slots are shared by every module, so one file
  could break `print` inside a module it imported. A declaration now shadows,
  and an assignment never introduces a name. That is what assignment already
  did for every other undeclared name. This reverses a v0.8 decision on purpose:
  it contradicted what v0.8 was for.

- **Prebuilt binaries.** `.github/workflows/release.yml` builds five targets,
  each on a runner of its own architecture so nothing is cross-compiled, and
  attaches them to a **draft** release with one `SHA256SUMS`. A tag should build
  a release, not announce one.

  `scripts/install.sh` is POSIX sh and refuses rather than guesses: an unknown
  platform, a missing checksum file, or a checksum that does not match all stop
  it, because a wrong binary installed quietly is worse than no binary.

- **crates.io.** `cargo publish --dry-run` is clean at 59 files and 162 KiB
  compressed. The README image had to become an absolute URL, because crates.io
  does not resolve a relative image path and the logo would have been broken on
  the page most people see first.

- **The word "small" is retired**, in the three places it was a claim rather
  than ordinary English. 9,936 lines now, which makes the case by itself.

Two things did not go to plan, both recorded because the next person will hit
them:

- **The Node 24 bump is three of four.** `checkout`, `cache`, and `deploy-pages`
  declare `node24` in their new majors. `upload-pages-artifact` is a composite
  action in both v3 and v4 and calls `upload-artifact`, which is still `node20`.
  v4 is worth taking for pinning its inner action to a SHA, but it does not
  reach node24 and nothing here claims it does.

- **`workflow_dispatch` only works from the default branch.** Dispatching the
  release workflow while it lived on a feature branch returned a 404 that named
  nothing. The order that works is: merge to `main`, dispatch to prove all five
  platforms build and run without publishing, and only then push the tag.

## 2.1: one builtin, and the check that should have caught it

Shipped. The first 2.x release, and it exercises section 2.3 of the guarantee
rather than testing it: adding a builtin is the one thing a minor version is
most clearly allowed to do.

- **`mod(n, d)`, a floored remainder**, contributed in #54, closing #44. `%`
  truncates toward zero and stays that way; `mod` is the wrapping form that a
  ring buffer and a clock face want, and it had been written by hand as
  `((n % d) + d) % d` in the example games.

- **The float form is built on `%`, not on `a - d * floor(a / d)`.** The
  textbook spelling shipped in the pull request and was wrong twice: it
  evaluates `inf * 0.0` for an infinite divisor, so `mod(1.0, inf)` answered
  `nan` where `%` answers `1.0`, and it multiplies a rounded division back up,
  so `mod(1e20, 3.0)` answered `0.0` where the answer is `1`. Both were found
  by asking what the four builtins 2.0 taught to refuse would do here.

  **The lesson is that a new builtin inherits the last release's arguments.**
  2.0 spent a whole part on refusing to invent a `nan`, and a builtin added a
  week later reintroduced one, because nothing connected the two. A rule that
  lives only in a changelog gets re-broken by the next thing that lands.

- **CI now checks the language reference the way it checks the grammar.** The
  same pull request edited the generated file by hand and brought in a carriage
  return and a stray navigation footer, and three platforms went green over it.
  Two files are generated and only one was checked; the checked one has never
  drifted and the unchecked one drifted the first time it was touched. That is
  not a coincidence worth arguing with.

  Writing the check taught its own lesson: the first version of it passed
  against both defects, because injecting them into the working tree proves
  nothing when the script overwrites the file before the diff runs. **A guard
  has to be shown failing.** Both defects were replayed as commits before it
  landed.

## 2.0: the language stops making exceptions for itself

Shipped, in six parts. A major version is the project's single most expensive
move, because the README's front page had been promising for thirteen releases
that nothing would change, so the whole plan was built around one question:
**what is bought for it**.

The answer was two things that could not be had any other way, and everything
else rode along, because a break costs the same whether one thing changes or
six.

- **Sixteen words became keywords**, fifteen of which still mean nothing. That
  is the keyword budget spent once instead of one word per major version.
- **A negative index counts from the end**, in `[]`, `slice` and `insert`.
- **`index_of` and `find` give `nil`**, which was not a choice but a
  consequence.
- **`match`**, with guards and several cases per arm. Closes #48.
- **Parameter defaults and `...rest`**. Closes #45 and #50.
- **Four builtins refuse rather than inventing an answer.** Closes #52.

Seven things worth carrying forward:

- **Ask what the break buys before listing what it changes.** The list of
  breaking changes was easy and nearly wrong: #52 was on it first and turned out
  to be worth nothing on its own, which the issue says itself. The two items
  that justified the version were the keyword budget and negative indexing, and
  neither was the obvious candidate. A major version is bought, not filled.

- **A sentinel and a new meaning for the same value cannot ship apart.**
  `index_of` returning `-1` was safe for as long as no index could be negative.
  The moment `-1` named the last element, `a[index_of(a, missing)]` answered
  with it: a wrong answer replacing an error. Neither change is wrong alone and
  the pair is a trap, which is the kind of thing only a written-out plan finds.

- **Check a keyword list against the builtin names before agreeing to it.** Of
  seventeen candidates, exactly one collided, and it was `type`, a builtin this
  repository's own documentation calls in eleven places. The check took one
  shell loop and came after the list was settled, which is one step later than
  it should have. It is a test now.

- **Read the issue's own examples before building what the issue asks for.**
  Recorded in 1.11 and paid off here: #48's `match` needed guards and multi-case
  arms, which were on nobody's question list until someone grepped the three
  games it was filed for. That discovery is what moved it out of 1.11, and it is
  why the version that shipped is useful.

- **A migration tool should not reformat, and should run from the new binary.**
  Reprinting the AST was the obvious reuse and would have buried two renamed
  words in a diff touching every line. And the program that needs migrating is
  exactly the program the new lexer refuses, so `migrate` reads a version 1
  program on purpose: without that, upgrading first and migrating second, which
  is the order most people use, means reinstalling the old release to get out.

- **Two forms of one construct is a shape, not a special case.** `if` grew a
  value form in 1.11 and `match` copied it exactly, down to one expression per
  arm and the position deciding which form is built. Nothing new had to be
  decided, and a reader learns one rule rather than two. Both times the first
  golden cases were written as bare statements and read `ok nil`, which is the
  same trap twice and the right behaviour both times.

- **`cargo test` stops at the first failing target.** A stale README count in
  `documentation` hid four real golden failures for a whole part.
  `--no-fail-fast` from here.

## 1.12: the last version 1

Shipped. It adds nothing to the language. It closes the two defects the 2.0
audits turned up and builds the way across, in four parts.

- **An import alias no longer overwrites a builtin for every file.**
- **`min` and `max` compare two large integers exactly**, the way `<` and `sort`
  already did.
- **`miru migrate`**, which renames the sixteen words 2.0 reserves and reports
  the two places where a working call changes meaning.
- **The guarantee gains a section 7**: 1.x ends here, and there is no
  maintenance branch.

Five things worth carrying forward:

- **An audit aimed at the next major found two defects for this one.** Both
  were confirmed by running the shipped 1.11 binary rather than by reading the
  source, and both were legal to fix in a 1.x because the specification already
  said what should happen. Neither would have been found by looking for defects:
  they turned up while asking what 2.0 would have to change.

- **A fix that a type exists to prevent still has to use the type.** `Ordered`
  was extracted so the two forms of `sort` could not come to disagree about how
  values order, and its doc comment says so. `min` and `max` were left outside
  it and duplicated the decision, so they came apart exactly as predicted, and
  gave the smaller of two large integers. Extracting a decision is only half of
  it; the other half is that every caller asks.

- **Cargo can be wrong about what it built.** The first run of a new test failed
  identically before and after the fix, and the reason was a binary from the
  previous day that `cargo build` reported as up to date. Fifteen minutes went
  into re-reading correct code. `cargo clean -p miruscriptx` is in AGENTS.md for
  the opposite case, a test passing that should not; it is worth reaching for in
  this one too, whenever a change appears to have no effect at all.

- **A migration tool should not reformat.** Reprinting from the AST was the
  obvious reuse, and it would have buried two renamed words in a diff touching
  every line. Working from token spans keeps everything else exactly where the
  author left it, so the change a person has to review is the change that was
  made. A migration nobody can check is one they have to trust.

- **Check a keyword list against the builtin names before reserving it.** Of the
  seventeen words settled for 2.0, exactly one collided: `type` is a builtin
  that this repository's own documentation calls in eleven places. Reserving it
  would have deleted `type(x)` in exchange for a construct no issue has asked
  for. The check took one shell loop and came after the list was agreed, which
  is one step later than it should have.

## 1.11: a branch that gives a value

Shipped. One addition and one documented inconsistency, in three parts. The
release was planned as two features and shipped as one, which is the plan
working rather than failing: it was ordered so that the second could slip, and
it did, for a reason found by checking rather than by running out of time.

- **`if` gives a value**, and `? :` is declined for good. Closes #49.
- **`pow` gives `nan`** where `sqrt` refuses, documented rather than corrected,
  because correcting it needs version 2.
- **`match` slipped to 1.12.** Still open as #48.

Five things worth carrying forward:

- **Read the issue's examples before building what the issue asks for.** #48
  wanted `match` to replace the `else if` chains in three games. Every one of
  those chains carries an extra predicate (`&& fits(..)`, `&& facing_y == 0`)
  and two of them want several cases in one arm. A `match` on the value alone
  fixes none of them. That is two more design decisions than the issue had
  settled, discovered in the time it took to grep for `pressed ==`. Section 2.1
  freezes syntax from the release that adds it, so the cost of improvising them
  would have been permanent.

- **A release ordered so its tail can fall off does not need rescuing when it
  does.** 1.10's plan carried the same warning about #42, which landed. 1.11's
  carried it about #48, which did not. The warning is worth writing either way,
  because the alternative is deciding under pressure whether to ship something
  half-designed.

- **The hard part of an expression form is the stack, not the parser.** An arm
  that declares a local leaves that local underneath the arm's value, and
  neither `Pop` nor `CloseUpvalue` can reach past the top of the stack to get
  it. Restricting an arm to one expression made the whole feature need no new
  opcode: it is the statement form's bytecode with the two `Pop`s removed. The
  general form stays addable, because it is an error now.

- **Scope a new rule to a position, not to a construct.** "A block's value is
  its trailing expression" is the natural way to describe this feature and it is
  a 2.0 change: `fn f() { 1 }` returns `nil` today, and that phrasing silently
  makes it return `1`. Measuring one function before writing any code was the
  whole cost of finding it.

- **Two forms of one keyword must print one way.** The formatter folded
  `else { if .. }` into `else if ..` for statements and not for expressions, so
  a chain came back reshaped depending on which form it was. Nothing failed
  except the test written to look for it.

## 1.10: arrays and maps, said once

Shipped. Four additions, in five parts, chosen from the fourteen issues open
after 1.9 because they form one release rather than four errands: share or copy,
walk a map's entries, take a pair apart, count in either direction. Each was an
error before, so section 2.1 of the guarantee covered all of it.

- **`copy(v)`**, shallow and named so. Closes #39.
- **`range` takes a step**, so a loop can count down. Closes #41.
- **`for key, value in map`**, and `for i, x in array`. Closes #46.
- **`let [x, y] = pair`**, in a `let` or either position of a `for`. Closes #42.

Five things worth carrying forward:

- **An error is the cheapest thing a language owns, and the only one it can
  spend later.** Three decisions in this release turned on it. `for x in m`
  stays an error because a key and a value are each a reasonable reading, and
  section 2.3 would freeze whichever was picked. A pattern refuses a length
  mismatch rather than padding with `nil`, because padding turns a changed
  return value into a `nil` several lines away. Assignment does not destructure,
  because `[a, m.x, arr[0]] = ...` has a question behind it that `let` does not.
  All three remain additive in a later 1.x. None of them would have been
  reversible.

- **The empirical test for whether a 1.x may add syntax is "does it error
  today?"**, and running it takes seconds. `for k, v in m` was
  `expected 'in' after the loop variable but found ','`. `let [` was
  `expected an identifier after 'let' but found '['`. Neither needed an argument
  about the guarantee; both needed one command.

- **A feature that falls out of a recursion is smaller than one that enumerates
  its cases.** A pattern is a binding target, `let` and `for` both bind, so both
  take one, and `let [[a, b], c]`, `for [x, y] in cells`, and
  `for i, [x, y] in cells` are then not features at all. The alternative was
  three special cases and a decision about each. One new opcode checks the array;
  every element comes out through the `Index` a program would have written.

- **Two hidden locals are cheaper than moving the ones above them.** A bracketed
  pattern keeps the array it took apart as a hidden local for the rest of the
  block, exactly as a `for` loop keeps `$seq` and `$idx`. Removing it would mean
  renumbering every local declared after it. It costs one stack slot and no
  instruction, and the first design that tried to be tidier about it needed a new
  opcode and a renumbering pass.

- **A limit that protects one recursive walk protects all of them, but only if
  something counts.** A pattern is walked by the compiler and the formatter, so
  an uncounted one aborts the process rather than reporting, which is the class v1.0
  spent a milestone closing. The parser's existing `enter` covered it for the
  cost of two lines. The test for it belongs in `tests/golden.rs`, which spawns
  the 64 MiB thread the language assumes; written as a unit test it overflowed
  libtest's 2 MiB and measured the harness instead.

## 1.9: characters, and saying a thing once

Shipped. Six additions and one fix, in seven parts. Every addition was an error
before, so section 2.1 of the guarantee covered all of it and none of it needed
a version 2.

- **`f"..."`**, **compound assignment**, **`s[0]`**, **`chr` and `ord`**, and
  **`repeat`, `pad_left`, `pad_right`**. Closes #43, #36, #37, #35, #38, #47.

- **An escape sequence split across two reads no longer vanishes on Windows.**
  Closes #53.

Five things worth carrying forward:

- **A fifth release in a row where a hand-kept list had drifted.** The editor
  grammar had been missing all eight of 1.8's builtins since the day it shipped,
  and `editors/README.md` said 53 where the answer was 61. Both are generated
  from `BUILTIN_NAMES`; the generator had simply not been run. The script's own
  comment predicted exactly this. **Being generated is not a guard; running the
  generator in CI is**, and that check now exists and has passed on every run
  since.

- **A verification that can only confirm what you already believe is not one.**
  A tetris test failed on Windows. The diagnosis, gravity racing key arrival,
  was plausible, and it was checked against all eight gravity phases and found
  solid. That check shifted the race uniformly, which a pipe never does. The
  fix shipped, and the next run came back **byte-identical**, which was the real
  evidence and had been available immediately: a board that does not change when
  you change the variable means you changed the wrong variable. The cause was in
  a comment in `src/keyboard.rs` that had named the failure and only got its
  likelihood wrong.

- **Building is not testing.** Adding two opcodes mid-enum renumbers every
  opcode after them, and `OPCODES` is a hand-kept table that has to move in
  step. `cargo build` passed; the disassembler printed `RETURN` where `DUP2`
  belonged. A test written by whoever built that table asserts each entry sits
  at its own discriminant and names the one that does not.

- **The formatter decides where sugar is expanded.** f-strings expanded in the
  parser passed every test written for them, and then `miru fmt` printed
  `"n is " + str(n) + "!"` and rewrote the author's f-string away. The formatter
  reprints the AST, so the AST has to keep what was written. No test caught it;
  running `miru fmt` on a scratch file did.

- **The refusals a feature inherits are cheaper than the ones it invents.**
  `chr` consults the same `char::from_u32` the `\u{...}` escape does, so the two
  cannot drift and a program meets one message rather than two. `s[0]` took the
  wording of `array_index`. Neither needed a decision, because the decision had
  been made years earlier and written down.

## 1.8: pace a loop, poll a key, draw a frame

The language could compute anything and could not show it happening. 1.8 is the
release that lets you write a small game and run it in a terminal.

**The gap was found by writing the program, not by listing features.** Snake was
attempted in 1.7 and the four places it broke, in the order it broke, became the
release:

| What happened | What was missing |
| ------------- | ---------------- |
| `[[nx,ny]] + slice(...)` failed | joining two arrays |
| every frame scrolled instead of redrawing | a screen to clear |
| an unpaced loop ran 7,918,493 turns a second | a way to sleep |
| three keys piped in ran the loop exactly three times | a way to poll |

Nothing else went in. A feature list drawn up in advance would have had colour
on it, and colour would have been the largest thing in the release and the least
necessary.

Three things worth carrying forward.

- **The obvious API was wrong, and the reason was an existing meaning.** The
  natural way to poll is a timeout on `read_key`. But `read_key` already gives
  `nil` for end of input, and a timeout would make `nil` mean "nothing yet" as
  well; a loop cannot tell those apart and spins forever on a closed stream. A
  second builtin keeps the old meaning intact. **`key_ready` reports that a read
  will not wait, not that a key exists**, and it is therefore `true` at end of
  input, which reads oddly and is the property the whole design rests on.

- **A capability is not an output stream.** `clear` writes an escape sequence,
  and the short way to ship it was through `Output`. That would have put
  `\x1b[2J` inside every `run_capture` string, so a golden test of any program
  that happened to clear would assert on control codes. It is a fourth
  capability instead, and the four drawing calls do nothing when the output is
  not a terminal, which is exactly what makes the games testable by piping.

- **One key per tick was a game design decision that looked like a testing
  compromise.** Snake drained its input queue at first, which made it untestable
  under a pipe because every key arrived in the first frame. Taking one per tick
  fixed the test, and it was also simply correct: a snake turns once per step,
  and three turns between two steps walks it into its own neck without that ever
  being drawn.

**Both CI failures after the release were in this same corner**, and both were
mine. The Windows half of `key_ready` answered `true` for anything that was not
a console, on the reasoning that a pipe reads promptly; the comment saying so
even named the case it got wrong and called it something nobody does. `pong`
does exactly that on purpose, and Windows CI failed on it: the ball drew zero
frames, because `key_ready` said ready and `read_key` then blocked. **A comment
admitting a gap is not a decision to leave it**, especially when a test in the
same commit walks into it. `GetFileType` now decides which question to ask, and
a pipe is asked with `PeekNamedPipe`.

The second was a race in a test I wrote: a loop bounded by three turns, against
a write from the parent that nothing ordered it with. It passed locally every
time and failed on Linux CI often enough to be worse than a plain failure. The
bound was there so a broken `key_ready` would fail rather than hang, which was
right; counting *turns* was the wrong bound, and a deadline keeps the property
without the race. **A bound meant to stop a hang should be measured in time,
because time is what a hang is made of.**

**The risk that could not be closed from here was the Windows half of
`key_ready`.** `GetNumberOfConsoleInputEvents` counts mouse movement, resizes,
focus changes, and key releases, none of which yield a byte, so counting would
report ready and the following read would block, hanging the game on a mouse
twitch. It peeks for a key-down record carrying a character instead. That path
has no test that runs on Linux and rests on the Windows leg of CI, which found
two faults in `read_key` in 1.6 and found this one too. What *can* be done from
Linux, and is worth doing before pushing, is `cargo check` and `cargo clippy`
against `x86_64-pc-windows-msvc`: no linker is needed, and it catches every
compile error and lint in code that cannot otherwise be built here.

**Releasing stopped depending on a `git push` of a tag.** Pushing `v1.8.0` from
one environment returned `send-pack: unexpected disconnect` on every retry while
branch pushes went through, which left a finished release with no way to publish
it. The release workflow now takes a version through `workflow_dispatch` and
drafts from it, creating the tag on GitHub's side from the commit being built.
The release stays a draft, because publishing is a person's decision; the tag is
not, because a release without one is not a release. An existing tag is refused
rather than moved, and a published release is refused rather than replaced.

Splitting that into a workflow that tags and a workflow that releases is the
obvious tidy-up and does not work: **a tag pushed with `GITHUB_TOKEN` does not
trigger `on: push`**, because GitHub suppresses that to stop workflows setting
each other off. The tag would be made and the release would never run.

**A Pages deploy stuck at `deployment_queued` is an environment waiting for
approval**, and the logs never say so. Four deploys in a row hit
`actions/deploy-pages`'s ten-minute limit reporting nothing but
`Current status: deployment_queued`. The cause was a protection rule on the
`github-pages` environment: every deployment sat pending a reviewer, and the
action has no way to report that, because from where it stands a queued
deployment and an unapproved one look identical. **The Actions run page says it
in one line, `is waiting for github-pages deployment approval`, and the job
log never will.** Read the run page before the log.

**Such a deploy cannot be fixed by re-running it either**, which is worth
writing down because pressing the button again is the obvious response. A
timing-out job ends with `Canceling Pages deployment...`, and **the deployment
ID is the commit SHA**, so a re-run asks for an ID already in a cancelled state
and GitHub answers `Deployment cancelled.` in seven seconds. Even with the gate
cleared, that particular SHA is spent; only a new commit can deploy.

That is also why a red Pages deploy is not automatically a broken site. The
build half of the workflow is separate and kept passing, and nothing under
`playground/` had changed since the last deploy that succeeded, so what was
already published was byte-for-byte what the failed runs would have published.
**Check what the site is actually serving before treating a red deploy as an
outage**: fetching the page and looking for a marker from the version in
question answers it in one request.

## 1.7: every error at once, a link to a program, and colour in an editor

Shipped. Three issues with nothing in common, which is why they could be built
and merged in any order, and **the tracker is empty for the first time since
1.0**.

- **Every syntax error is reported, not only the first.** A file with four
  mistakes took four runs to fix. Three rules bound the report and section 6.2.1
  of the specification is new and gives them. Closes #10.

- **A share link in the playground.** The program goes in the fragment of the
  address, which a browser never sends to a server, so a shared program reaches
  the person given the link and nobody else. Closes #9.

- **A TextMate grammar for editors.** `editors/vscode/`, which Visual Studio
  Code and Sublime Text both read. It colours the six classes the playground
  colours, taken from `class_of` rather than decided a second time. Closes #14.

Four things worth carrying forward:

- **The issue named a hazard that did not exist and missed the one that did.**
  #10 warned that recovery would drift the nesting counter, and calls it the
  condition most likely to be missed. Reading the three sites showed all of them
  already balanced, so recovery in `program` was correct for free. What actually
  bit was elsewhere: the lexer makes no newline token inside `(` or `[`, so one
  unclosed bracket removes every statement separator in the rest of the file and
  produced twenty errors burying the real one. The information is gone before
  the parser runs. Reading the code before designing around a warning saved the
  work; only running it found the real fault.

- **A guard with no test is not a guard.** The check that stops the parse when
  the nesting limit is hit could be deleted and every test still passed. It is
  covered now, by a case with a second mistake after the deep one that must not
  be reported.

- **The counts did not move, for the first time in five releases.** No builtin
  was added or changed, so plain 40, system 4, ambient 5, host 4, and 49
  reaching `call_native` all stayed put. That is exactly why the grammar's
  builtin list is generated from `BUILTIN_NAMES` by `scripts/build_grammar.sh`
  rather than typed: this release is the exception, not the rule.

- **Some things are checked by looking at them.** The grammar and the share link
  have no automated test between them, and both say so where a reader will find
  it. `editors/highlight-test.miru` holds a line for each rule a grammar written
  from regular expressions gets wrong; the encode and decode round trip was
  verified in node against six programs, but the page wiring was verified by
  opening the page. Saying which is which is the honest part.

## 1.6: three platforms, sorting by a key, and reading a key

Shipped. Three issues, and the first of them earned its place twice over.

- **The test suite runs on Windows and macOS.** CI had one job on Linux while
  the release workflow built a binary for five platforms, so a Windows binary
  was shipping that no test had ever exercised. Closes #12.

- **`sort` takes a key function.** `sort(people, fn(p) { return p.age })`. A
  key and not a comparator, which fits the shape `map`, `filter`, and `reduce`
  already have. Closes #6.

- **`read_key()`.** One key, without waiting for a line, which is what a game
  loop or a menu needs and what `input()` could never give. Closes #32.

Four things worth carrying forward:

- **The matrix paid for itself inside one release.** It went in first because
  #32 depended on it, passed every existing test on all three platforms on its
  first run, and then caught two faults in `read_key` that Linux could not
  see: an errno only Linux reports for a missing terminal, and a four-byte
  read that split an escape sequence where Windows has no way to fetch the
  rest. Ordering the work so the check existed before the code it would check
  is the whole lesson.

- **A count went down while a builtin was added.** `sort` moved from `define`
  to `define_host`, so the `BuiltinFn` count fell from 41 to 40 while
  `read_key` took the total from 52 to 53, and the number reaching
  `call_native` ended exactly where it started. Four releases in, these numbers
  have never once moved together.

- **A dependency that adds no crate is a different thing from a dependency.**
  `nix` and `windows-sys` became direct dependencies for raw terminal mode and
  `Cargo.lock` did not change: rustyline already brought both, at the same
  versions and features. `crossterm` would have added eight or so. Measuring
  that before choosing is why the answer was easy.

- **A test that cannot fail on your machine is worth writing anyway.** The
  Windows fault has a regression test that runs the decoder under the Windows
  condition, on any platform, and fails on Linux the moment the read size goes
  back to four.

## 1.5: a clock, chance, and programs worth reading

Shipped. Four builtins, a fourth kind of builtin to hold them, and the three
example programs the language could not have run a week earlier.

- **`now()`.** The milliseconds since 1970. The first builtin whose result the
  program's own source does not determine, and the end of the property that
  made the golden cases as simple as they are.

- **`random()`, `random_int(low, high)`, and `seed(n)`.** SplitMix64, written
  here rather than taken from a crate: thirty lines of arithmetic against a
  dependency the README would have to count.

- **Three examples.** A guessing game, a word frequency counter over a real
  file, and ten thousand dice rolls drawn as a histogram. Closes #4, which had
  asked for programs somebody would actually write and named the guessing game
  among them.

Four things worth carrying forward:

- **A capability is a value, and the reason is not the target.** The library
  must not call `SystemTime::now`, which panics on `wasm32-unknown-unknown`,
  and the fix is not a `cfg`. A `cfg` answers what the target supports; the
  question that decides this is what the embedder permits, and no target knows
  that. `Clock` is a separate trait from `System` because the browser
  playground has one and not the other, which is the case that proves the two
  are not one capability.

- **The counts moved again, and one of them did not.** Adding four builtins
  left the number taking a `BuiltinFn` at forty-one, because none of the four
  is a `define` call. The others went to forty-nine and fifty-two. This is the
  third release to move these and the first where a count of builtins stayed
  still while builtins were added.

- **A stale test binary gave a false green.** The specification cross-check
  passed with a builtin that was not in the specification, because the test
  binary had not been relinked after `BUILTIN_NAMES` grew. `cargo clean -p
  miruscriptx` showed two real failures. Yesterday the same trap ran the other
  way and produced a false red.

- **A seeded generator is not the same thing as randomness a test forbids.**
  Issue #4 said an example must not use random numbers, because its output has
  to be the same between runs. `seed` satisfies the requirement that rule was
  protecting, and all three new examples use chance and assert exact output.

## 1.4: a standard library that reaches further, and a map for a newcomer

Shipped. Four builtins, one defect closed, and the answer to the question a
first-time contributor actually asks.

- **`starts_with` and `ends_with`.** Asking about a prefix or a suffix meant
  arithmetic with `slice` and `len`.

- **`sum` and `product`.** Adding an array meant a `reduce` with a closure.
  `sum([])` is 0 and `product([])` is 1, which are the identity values and are
  what let the two compose.

- **A number can group its digits.** `1_000_000` reads. The separator has to
  sit between two digits, which is stricter than Rust and is one sentence in
  the specification instead of three.

- **`miru fmt` no longer writes a control character into your source.** A file
  holding `"\0"` came back holding a real NUL byte. True since v0.3 and
  reachable only through `\0` until 1.3 added `\u{...}`, which is both why
  nobody hit it and what fixed it.

- **`CONTRIBUTING.md` says where each kind of change lives**, which was
  findable only by reading commits.

Three things worth carrying forward:

- **A stale build can give a false red.** The golden tests failed against a
  library that had not been rebuilt while the lexer's own unit tests passed on
  the same change. `cargo clean -p miruscriptx` fixed it. The trap this project
  already recorded runs in both directions, and a stale red looks exactly like
  a real regression.

- **Count before correcting, again.** Adding four builtins moved three
  different numbers, and a fourth sentence turned out to have been wrong
  already: a doc comment said "the other forty are untouched", a figure that
  matches no count that can be reconstructed. It now states the fact without a
  number. A number nobody checks is a number that is wrong eventually.

- **A string comparison is the wrong instrument for a byte defect.** What hid
  the control character fault for four releases was that every test compared
  text, where the whole problem was a byte. The test that closes it reads the
  file back and inspects the bytes.

## 1.3: characters you cannot type, and errors that help

Shipped. Two changes, both about the person at the keyboard rather than about
what the language can compute.

- **`\u{...}` in a string literal.** One to six hexadecimal digits give the
  character with that value, so a character you cannot type finally has a
  spelling. Nothing below the lexer changed: strings were already UTF-8 and
  every builtin that measures one already counted characters. `miru fmt` writes
  the character rather than the escape, in the same way it writes `1.5` for
  `1.50`.

- **An error suggests the name you meant.** `undefined variable 'prnt'. Did you
  mean 'print'?`, and the same for an assignment, a map field, and a field of a
  caught error. At most one name, and only when it is close, because a message
  that guesses wildly sends the reader off before they have started looking.

This is also the first release to add syntax under the guarantee, which turned
out to have nothing to say about syntax added after 1.0. Section 2.1 says it
now, in the words section 2.3 already used for a builtin.

Three things worth carrying forward:

- **A bound can be load-bearing without looking it.** Six hexadecimal digits is
  enough for every character, so the limit reads like tidiness. Removing it and
  running `print("\u{FFFFFFFFFFFF}")` stops the process on `attempt to multiply
  with overflow`, and the release profile has overflow checks off, so there it
  would wrap and give some other character in silence.

- **Measure the rule before keeping it.** The suggestion threshold came from
  the issue and held up. The distance did not: plain Levenshtein charges two
  edits for a swap of two neighbouring letters, which is the commonest typing
  mistake there is, so it had nothing to say about `pirnt`, `puhs`, `tpye`,
  `kesy`, `exti`, `spilt`, or `jion`. On the five field names of an error it
  was worse than silent and answered `flie` with `line`. Counting the swap as
  one edit costs five lines.

- **A near miss is not the same as a missing name.** `print = 1` is refused
  because assignment does not introduce a name, not because `print` is
  misspelled, and `eprint` is one edit away. Without a guard the message would
  have told a correct spelling to try a different builtin.

## 1.2: a script that behaves like a program

Shipped. 1.1 gave the language files and a command line, which aims it at shell
pipelines, and then it could not participate in one. A script that found a
problem could print a complaint into the middle of the output its caller was
parsing, or raise an error and say nothing else. It could signal failure one
way: by failing.

- **Two output streams and a chosen exit code.** `eprint` is `print` to the
  diagnostic stream. `exit(n)` stops the program with a code from 0 to 255.
  `try` cannot catch an `exit`, which makes two things it cannot catch.

- **A map can lose a key.** `remove(m, k)` gives back the value the key held.
  Assigning `nil` never removed one: the key stayed and `len` still counted it,
  so a program that built a map could not filter one without rebuilding it.
  Arrays had `pop` from v0.2 and maps had nothing for ten releases.

- **Output is no longer lost when a program fails.** The error path returned
  without flushing, so a program that printed and then failed lost what it had
  printed. Found while adding `exit`, which always leaves as an error, but
  reachable long before it.

Three things worth carrying forward:

- **A green test can be a stale test.** `tests/specification.rs` reported four
  passes against a specification two edits out of date, and stayed green through
  a `touch` of the source and a delete of the test binary. Only
  `cargo clean -p` showed the two real failures. A stale pass and a true pass
  look identical, and the whole gate rests on believing a green run.

- **Count before correcting.** Three comments said "thirty-seven builtins". Two
  were right and one was wrong, and all three were lined up to be "corrected" to
  forty-four. There is no single number any more: 37 take a `BuiltinFn`, 41
  reach the caught-error guard, 44 exist. A test holds all three now.

- **Rebase merge orphans a stacked branch.** Merging the first two of five
  chained pull requests rewrote their commits, so the remaining three carried
  copies git treated as unrelated. No content conflicted, and the fix was
  `git rebase --onto` with the old base named, but it cost a rebase per merge.

## 1.1: files, and closing the abort class

Shipped. Not a milestone on the road above, which ended at 1.0. This is what a
version under the guarantee looks like: additions that leave every 1.0 program
meaning the same thing, and fixes for defects that should never have shipped.
[CHANGELOG.md](../CHANGELOG.md) has the detail; this is what it amounts to.

- **A program can read and write a file, and see its own command line.**
  `read_file`, `write_file`, `file_exists`, and `args`. Until this the language
  read stdin and wrote stdout and nothing else, which is the gap somebody hits
  first in a thing described as a scripting language. The capability is absent
  by default and only the `miru` binary grants it, so the playground refuses
  with a sentence and an embedder gets nothing until it asks.

- **The abort class is closed.** 1.0 stopped a self-referential *value* from
  killing the process and guarded comparing and printing to do it. Nobody asked
  what else walks a structure by recursion. Three more instances were there:
  deep source in the parser, a long chain of values in the destructor, and
  closures chained through their captures, which the audit found rather than a
  person reasoning about the code. `tests/never_aborts.rs` generates programs
  and requires that none of them kills the process, so the class stays closed
  by something other than remembering to check.

- **The interpreter chooses its own stack** rather than inheriting whatever the
  machine handed out, and the source limits are measured against it.

Two things worth carrying forward:

- **Fixing one instance of a class is not fixing the class.** Both post-1.0
  abort defects were of the class 1.0 thought it had closed. The way to find
  the rest was to ask which other code walks a structure by recursion, and to
  keep asking after the first answer.

- **One limit for two quantities was wrong twice.** The first attempt set it at
  64 and refused programs 1.0 ran, which was caught. The second set it at 1000
  for both how deeply a program nests and how long an expression is; that was
  right for the first and far too strict for the second, and it was caught only
  because somebody measured what 1.0 actually did before releasing. A number
  that looks like a limit does not announce itself as a regression.

## Known limitations

Defects found and reproduced but not yet scheduled into a milestone. Recorded
here rather than left in a conversation, so the next person to hit one finds it
already described instead of rediscovering it.

Nothing currently recorded.

(The multi-line callback defect logged in v0.7 was fixed in v0.8, which had the
lexer open anyway. Field assignment, logged in v0.8, was fixed in v0.9: `m.a = 1`
parses and assigns, and creates the field when it is absent, which is what
`m["a"] = 1` has always done. Reading a field that is not there stays an error,
because a misspelling on the way in is almost always a mistake and on the way
out almost never is.

v1.0 closed four more, none of which were ever logged here, because writing the
specification found all four before anybody could hit them: `filter` reading a
caught error as true, a self-referential value aborting the process, `for` over
a caught error reporting the type instead of the failure, and a module's runtime
error drawing its caret on the importing file. That is the argument for writing
a specification, stated as a fact rather than as a hope.

After 1.0 a fifth turned up, of the same class as one of those four and missed
for the same reason a test would have missed it. v1.0 stopped a self-referential
*value* from aborting the process, and guarded comparing and printing to do it.
Nobody asked whether the *parser* had the same problem. It did: deep enough
source overflowed the Rust stack in the parser, the compiler, the formatter, or
the destructor, with no message and nothing `try` could catch. Fixing one
instance of a class is not fixing the class, and the way to find the rest is to
ask which other code walks a structure by recursion.)

## How versions are cut

Through 1.0 the road ran in milestones, and work landed as small numbered
commits (for example `v0.2.1` through the final `v0.2.x`), with the last commit
of a milestone marking it complete. Every commit before 1.0 carries that prefix.

That convention ended with the road. A commit now carries no version prefix and
changes no version. The version in `Cargo.toml` moves when something is
released; until then a change is described under **Unreleased** in
`CHANGELOG.md`, and semantic versioning decides what the next number is.
