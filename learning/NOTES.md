# Aluminum Learning Notes

These are Claude's session notes for the learning plan in [`ROADMAP.md`](ROADMAP.md). They keep context between
sessions: where we left off, how the user likes to work, decisions made, a session log, and known misunderstandings.

- **`NOTES.md` (this file)** is the *memory*: read it first, in full, at the start of every learning session.
- **`ROADMAP.md`** is the *curriculum*: the day-by-day checklist. Read the day that "Where we left off" points to.

At the end of every session: tick finished items in `ROADMAP.md`, add a dated entry to the session log here, and update
"Where we left off."

---

## Where we left off

- **Next up: Day 5** (binary and decimal). Day 4 was finished on 2026-12-27. The user already previewed Day 5's
  place values and read a full byte by themselves, so Day 5 can move faster: focus on decimal-to-binary (the
  direction not yet seen) and the `jshell` checks.
- The user asked about switching to Neovim; the advice was to stay on IntelliJ for the Java phases and revisit
  around Phase 10, when `clangd` matters.

## Working agreement

- The user is an experienced software architect who knows multiple programming languages (primarily Java), but
  is **new to low-level work, C, and compiler internals**. They want to understand everything before delegating.
- **Starting from zero is deliberate, not a sign of inexperience.** The user is already very comfortable with
  architecture, systems design, and building things at scale (they built a game engine with extensions and other
  codebases around it). Don't over-explain high-level software concepts like modules, abstraction, APIs, or
  testing in general. Spend the time on the low-level fundamentals instead.
- **The user mostly worked through GUIs, not the terminal.** They've touched the `git` command, but mostly used
  GitHub's website and the GitHub Desktop app. When teaching a terminal or Git command, it helps to connect it to
  the GUI action they already know (for example, "this is the Commit button in GitHub Desktop").
- **The user writes about 80% of the code.** Claude writes only one or two small supporting pieces per task (for
  example, an exception class the user's code throws), and explains them.
- **Don't default to handing over pre-written tests to make pass.** Often ask the user to write the tests themselves.
- **One topic per sitting.** On 2026-12-03 the user said too much was being "thrown at me all at once." Don't stack
  new concepts (for example hex, endianness, signedness, and bit operators all in one session).
- Explain **why before how**. Use analogies from **game engine design** (the user built a 2D game framework and knows
  it well), **Minecraft**, and **Roblox**. End complex explanations with a short check-in question.
- Commit only once the user understands what's in the commit. Follow `AGENTS.md` for commit style.
- The user is still getting used to the terminal. Remind them they can run commands with `! <command>` in the
  Claude Code prompt.
- **A `!` command can't carry a message.** Running `! <command>` sends only the command, so the user can't answer
  a question in the same turn. When asking them to run something *and* answer a question, expect two turns, or put
  the question after they've run it. Don't treat a bare command result as a skipped answer.

## Decisions made

- **2026-11-23: Aluminum writes its own class file parser** instead of using the JDK's `java.lang.classfile` API.
  Reason: that API rejects class files newer than the JDK running the compiler, which conflicts with the goal of
  supporting any Java version. It also keeps the whole stack owned by Aluminum.
- **Parser layering (step 2 of the compiler TODO):** 2a constant pool, 2b class structure, 2c `Code` attribute
  decoding, 2d IR and text dump. Test 2a to 2c against `javap`.
- **Forward compatibility rule:** unknown attributes are kept as raw bytes and skipped (they have a length). Unknown
  constant pool tags are a hard error (pool entries have no length, so they can't be skipped).
- **Bad input is rejected loudly, never skipped.** For example, a `.class` file without `cafe babe` is an error that
  names the file and the offset.
- **2026-12-03: Java compiler track first, C later.** The C fundamentals and the runtime (allocator and GC) come after
  the class file parser and IR.

## Session log

- **2026-11-23:** Discussed what to build first. Compiled `playground/hello/Hello.java` (a class with
  `static int add(int a, int b)`). Walked through the header and constant pool entries #1 to #10 by hand with `xxd`,
  then installed ImHex and opened the file with its Java class pattern.
- **2026-12-02:** Wrote a `ByteReader` (the user wrote `u2()` as `(u1() << 8) | u1()`), then explained endianness,
  signed bytes, and bit operators in one long session.
- **2026-12-03:** The user felt overwhelmed and asked to restart from scratch at a slower pace, writing the code
  themselves. History on `master` was **rewritten** back to commit `e9f10c3` (build files, CI, the empty CLI, and an
  empty C runtime skeleton). This removed the byte reader **and** the runtime object layout, allocator, mark-sweep
  GC, and their tests.
- **2026-12-03 (Day 1):** Finished Day 1. Covered the shell, the working directory, absolute vs. relative paths,
  `pwd`, `ls` and `ls -F`, `cd`, `..`, `&&`, `cat`, `less` (search and `q`), `mkdir` (and `-p`), `Ctrl+C`, and Tab
  completion. Also touched on execute permission and the shebang in `gradlew`, how error messages are laid out, and
  `sudo`. The user moved through the compiler's package folders and back up nine levels with `..`. They enjoy the
  terminal. The user switched to their own Linux terminal partway through, because Claude Code's `!` shell is a
  separate shell with its own working directory.
- **2026-12-04 (Day 2):** The user already knew the repo layout, Gradle, and the build rules, so Day 2 was rewritten
  to cover only the Git CLI. In `~/git-practice` they made three commits and learned untracked vs. modified,
  `git add`, `git restore --staged` (and that plain `git restore` discards work), `git diff` vs. `git diff --staged`,
  `git show`, `git log --oneline`, and committing in the editor. Their Git editor is **nano**, not vim, so the vim
  kit was only shown as a reference. Then covered `origin`, `origin/master` as a cached copy, and why a push is
  rejected when GitHub has commits you don't. Ended by committing and pushing the Day 2 changes from the terminal.
  GitHub Desktop analogies (checkboxes = staging) worked well.
- **2026-12-05 (Day 3):** Checked the JDK with `javac -version` and `which` (SDKMAN's `current` is 25; Claude's own
  shell is on JDK 21, so the user runs Java tools in their own terminal). In `playground/day3` the user wrote `Empty`,
  `OneField`, and `OneMethod`. Covered the default constructor (copies the class's access), `<init>` and `()V`, the
  hidden `super()` call (`aload_0`, `invokespecial`), `this` as the hidden slot 0 in instance methods but not static
  ones, `iload`/`iadd`/`ireturn`, and `dup`/`getfield`/`putfield` (the user experimented with a field and `count++`
  on their own). With `javap -v -p` they read the version, followed the Methodref chain, and used `>` and `diff` to
  see what one added method changes (new Utf8, renumbered entries, `()V` reused). Ended with a short `jshell` tour.
  The user connected `this` to `self` in Python and Luau's `:` syntax, which landed well.
- **2026-12-27 (Day 4):** Bits as Minecraft redstone levers (each lever doubles the patterns), bytes as the smallest
  addressable piece, and files as rows of bytes whose meaning comes from the format. The user answered "4 levers =
  16 patterns" correctly. Their first count to 16 went wrong at 4 (see misunderstandings); showing 4 to 8 with fixed
  4-wheel columns and arrows under each wheel fixed it, along with the decimal 99 -> 100 analogy. Check answer: "it
  exceeds the 256 patterns," refined to "0 to 255, so even 256 doesn't fit." They asked for a trick, got the
  8-4-2-1 place values as a Day 5 preview, and then read `10011001` = 153 on their own. They also asked whether it
  extends past 8 bits and worked out `00000100 10011001` = 1177 as one 16-bit number (a Day 7 preview,
  `first * 256 + second`). Mentioned that 153 comes back as a negative `byte` on Day 9.

## Things the user has already seen once (expect faster review, but don't skip)

- Reading `xxd` output and offsets, the `cafe babe` magic number, and versions (major 69 = Java 25).
- The constant pool as an "asset registry," with tags `01` Utf8, `07` Class, `0a` Methodref, and `0c` NameAndType.
- ImHex: the Hex editor, Data Inspector, Pattern editor, and Pattern Data panels. The Java class pattern is installed
  at `/usr/share/imhex/patterns/java_class.hexpat`.
- Binary place values (`128 64 32 16 8 4 2 1`) and reading a byte by adding them (Day 5 preview, on Day 4).
- Combining two bytes into one 16-bit number as `first * 256 + second` (Day 7 preview, on Day 4).

## Misunderstandings seen so far (revisit these on the related days)

- Thought `01` marks the start of *every* entry. It's the Utf8 tag; nothing marks a boundary (Day 24).
- Mixed up the **tag** (an entry's kind) with the **entry number** (its position, which isn't stored) (Day 24).
- Thought the `00` in `00 0f` was a tag. `00 0f` is one 2-byte number (Day 7).
- Read hex `0f` as 10 instead of 15 (Day 6).
- Read little-endian `00 01` as 1 instead of 256 (Day 8).
- Wasn't sure why `u2()` shifts by 8 but `u4()` shifts by 16 (Day 11).
- Read the 2-byte index in `07 00 0e` as a length. Only Utf8 has a length (Day 25).
- When asked whether the path typed after `cd` was relative, answered about `pwd`'s output (which is always
  absolute) instead. Corrected on Day 1 by separating the path typed from the path printed.
- Expected `mkdir` on an existing folder to make it again. It refuses with "File exists"; `-p` allows it (Day 1).
- Hit "No such file or directory" because a `!` command ran in Claude Code's shell, which was still in
  `aluminum-compiler`, while their own terminal had moved. Each shell has its own working directory (Day 1).
- Read "On branch master" plus "working tree clean" as "up to date with master." The branch line only names the
  branch; the "up to date with 'origin/master'" line appears only when there's a remote (Day 2).
- Called a staged change "already committed." Staged means the checkbox is ticked, not saved (Day 2).
- Read a diff's unchanged context lines (leading space) as the diff printing the whole file. Only `+` and `-`
  lines are changes (Day 2).
- Thought `iadd` adds everything on the stack. It pops exactly two values and pushes one (Day 16).
- Thought a method gets no `this` because the class has no fields. It's `static` that removes `this` (Day 16).
- Expected a non-static `add` to start with `aload_0`. `this` sits in slot 0 but is only loaded when the body uses
  it; the body becomes `iload_1`, `iload_2` (Day 16). The user then verified this themselves.
- Counted binary by adding a new digit on the left and flipping it (`11, 110, 111, 1110, ...`) instead of resetting
  every trailing `1` to `0` and carrying (Day 4). After the fix, skipped 11 (`1010` -> `1100`) by carrying when the
  right wheel was `0`, and didn't know what follows `1111`. Both fixed the same day.
- Called powers of two "squared powers" (Day 5).
- Wrote a byte with 7 digits (`0000100`). A byte is always written with 8 (Day 5).
- Said a class file has "no minor version." It has one; it's just 0 (Day 23).
- Guessed constant pool entries were renumbered because of the JVM's expected order. Entry numbers are positions and
  aren't stored, so inserting one shifts the rest (Day 24).

## Handy facts

- `playground/` is git-ignored through `.git/info/exclude` (local only). Regenerate the example with
  `javac --release 25 Hello.java` inside `playground/hello/`.
- ImHex numbers constant pool entries from `[0]`, while the JVM numbers them from `#1`.
- The user's personal TODO list for the compiler lives outside the repo.
- The user's Git editor is nano (`Ctrl+O` then `Enter` saves, `Ctrl+X` exits). `~/git-practice` is their throwaway
  Git sandbox.
