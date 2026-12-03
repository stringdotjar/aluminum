# Aluminum Learning Roadmap

This is a day-by-day path from "never looked at a class file" to a working Aluminum compiler. Each **day** is one
topic, sized to be learned in a single sitting. Nothing here assumes you already know compilers, C, or JVM internals.

Building a compiler is a big, layered project, so this roadmap is long on purpose. Don't rush it. A day that takes two
sittings is fine. Skipping ahead before something has clicked is what makes later days feel like too much.

---

## How to use this roadmap

- **One day = one topic.** Finish (or consciously pause) a day before starting the next.
- **Every line is a checkbox.** Tick the small items as you go, and tick the day itself once you're comfortable
  explaining its idea in your own words.
- **Read** items point at sections of the specifications. Read them on your own time, before or after the session.
  Specs are dense; it's normal to understand only half on a first read. The session fills in the rest.
- **Learn** items are what we talk through together.
- **Do** items are hands-on, and **you** do them. Items marked **(Claude)** are small supporting pieces Claude writes
  for you to use, read, and question.
- **Check** items are short questions to answer in your own words. If you can't answer one yet, that's the signal to
  slow down, not a failure.
- **Tests:** on coding days you'll often write the tests yourself. Claude may suggest *what* to test, but writing them
  is part of the habit you're building.

### Reference links

- **JVMS** = The Java Virtual Machine Specification, Java SE 25:
  <https://docs.oracle.com/javase/specs/jvms/se25/html/index.html>
  - Section links follow the pattern `jvms-<chapter>.html#jvms-<section>`, for example
    [JVMS §4.4](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.4).
  - **Chapter 7** is a table of every opcode by number:
    <https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-7.html>
- **JLS** = The Java Language Specification, Java SE 25:
  <https://docs.oracle.com/javase/specs/jls/se25/html/index.html>
- **LLVM Language Reference:** <https://llvm.org/docs/LangRef.html> (only needed from Phase 9 on)

---

## Notes for Claude (read this first every session)

These notes keep context between sessions. Update them at the end of every session: tick finished items, add a dated
entry to the session log, and update "Where we left off."

### Where we left off

- **Next up: Day 2** (the repo, Gradle, and Git). Day 1 was finished on 2026-12-03.
- On Day 2, teach the five-minute vim survival kit (`i` to type, `Esc` then `:wq` to save and quit, `:q!` to
  abort), since `git commit` may open vim. The user asked about switching to Neovim; the advice was to stay on
  IntelliJ for the Java phases and revisit around Phase 10, when `clangd` matters.

### Working agreement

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

### Decisions made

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

### Session log

- **2026-11-23:** Discussed what to build first. Compiled `playground/hello/Hello.java` (a class with
  `static int add(int a, int b)`). Walked through the header and constant pool entries #1 to #10 by hand with `xxd`,
  then installed ImHex and opened the file with its Java class pattern.
- **2026-12-02:** Wrote a `ByteReader` (the user wrote `u2()` as `(u1() << 8) | u1()`), then explained endianness,
  signed bytes, and bit operators in one long session.
- **2026-12-03:** The user felt overwhelmed and asked to restart from scratch at a slower pace, writing the code
  themselves. History on `master` was **rewritten** back to commit `e9f10c3` (build files, CI, the empty CLI, and an
  empty C runtime skeleton). This removed the byte reader **and** the runtime object layout, allocator, mark-sweep
  GC, and their tests. The old commits are kept only in a **local** branch, `backup/before-restart` (never pushed).
  Don't copy code from it; the user is rewriting everything themselves. This roadmap was created.
- **2026-12-03 (Day 1):** Finished Day 1. Covered the shell, the working directory, absolute vs. relative paths,
  `pwd`, `ls` and `ls -F`, `cd`, `..`, `&&`, `cat`, `less` (search and `q`), `mkdir` (and `-p`), `Ctrl+C`, and Tab
  completion. Also touched on execute permission and the shebang in `gradlew`, how error messages are laid out, and
  `sudo`. The user moved through the compiler's package folders and back up nine levels with `..`. They enjoy the
  terminal. The user switched to their own Linux terminal partway through, because Claude Code's `!` shell is a
  separate shell with its own working directory.

### Things the user has already seen once (expect faster review, but don't skip)

- Reading `xxd` output and offsets, the `cafe babe` magic number, and versions (major 69 = Java 25).
- The constant pool as an "asset registry," with tags `01` Utf8, `07` Class, `0a` Methodref, and `0c` NameAndType.
- ImHex: the Hex editor, Data Inspector, Pattern editor, and Pattern Data panels. The Java class pattern is installed
  at `/usr/share/imhex/patterns/java_class.hexpat`.

### Misunderstandings seen so far (revisit these on the related days)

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

### Handy facts

- `playground/` is git-ignored through `.git/info/exclude` (local only). Regenerate the example with
  `javac --release 25 Hello.java` inside `playground/hello/`.
- ImHex numbers constant pool entries from `[0]`, while the JVM numbers them from `#1`.
- The user's personal TODO list for the compiler lives outside the repo. Its step 1 (runtime allocator and GC) was
  marked done before the restart and is now undone.

---

## Phase 0: Getting comfortable with the tools

- [x] **Day 1: The terminal**
  - [x] Learn: what a shell is, the working directory, and paths (absolute vs. relative).
  - [x] Learn: `pwd`, `ls`, `cd`, `cat`, `less`, `mkdir`, and how to stop a command with `Ctrl+C`.
  - [x] Learn: running a command from Claude Code with `! <command>`.
  - [x] Do: move around the repo using only the terminal, and look inside `aluminum-compiler/` and `aluminum-runtime/`.
  - [x] Check: what's the difference between `cd aluminum-compiler` and `cd /aluminum-compiler`?

- [ ] **Day 2: The repo, Gradle, and Git**
  - [ ] Read: `AGENTS.md` at the repo root, all of it.
  - [ ] Learn: the three modules (compiler, annotations, runtime) and what each one is for.
  - [ ] Learn: `./gradlew build`, where the Java sources and tests live, and what `-Xlint:all -Werror` means.
  - [ ] Learn: the Git workflow here: `git pull`, `git status`, `git add`, `git commit`, `git push`, and the commit
    message style.
  - [ ] Do: run `./gradlew build` yourself and find the test report it writes.
  - [ ] Check: why does a single compiler warning fail this build?

- [ ] **Day 3: `javac`, `javap`, and `jshell`**
  - [ ] Learn: `javac` turns `.java` into `.class`, and `javap` turns `.class` back into something readable.
  - [ ] Learn: `javap`, `javap -c`, and `javap -v -p`, and what each one adds.
  - [ ] Learn: `jshell` as a scratchpad for trying Java one line at a time (you'll use it a lot in Phase 1).
  - [ ] Do: in `playground/`, write three tiny classes (empty, one field, one method) and compare their `javap -v`
    output.
  - [ ] Check: what changes in `javap -v` when you add one method?

## Phase 1: Numbers, bits, and bytes

- [ ] **Day 4: Bits and bytes**
  - [ ] Learn: a bit is 0 or 1, a byte is 8 bits, so a byte has 256 possible patterns.
  - [ ] Learn: why computers and files store everything as bytes.
  - [ ] Do: on paper, count in binary from 0 to 16.
  - [ ] Check: why can't one byte hold the number 300?

- [ ] **Day 5: Binary and decimal**
  - [ ] Learn: place values (ones, tens, hundreds in decimal; ones, twos, fours, eights in binary).
  - [ ] Do: convert 10 numbers from binary to decimal and 10 from decimal to binary, by hand.
  - [ ] Do: check your answers in `jshell` with `Integer.toBinaryString(...)` and `Integer.parseInt("...", 2)`.
  - [ ] Check: what is the biggest number 8 bits can hold, and why?

- [ ] **Day 6: Hexadecimal**
  - [ ] Learn: hex digits `0-9` and `a-f` (a = 10, f = 15), and why one hex digit is exactly 4 bits.
  - [ ] Learn: why two hex digits are exactly one byte, and why hex dumps use hex instead of decimal.
  - [ ] Do: convert between hex, binary, and decimal (for example `0f`, `45`, `ca`, `ff`, `100`).
  - [ ] Do: check with `printf '%d\n' 0x45` in the terminal and `0x45` in `jshell`.
  - [ ] Check: what is `0x0f` in decimal? What about `0xf0`?

- [ ] **Day 7: Numbers bigger than one byte**
  - [ ] Read: the introduction of [JVMS chapter 4](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html)
    (the part before §4.1 that defines `u1`, `u2`, and `u4`).
  - [ ] Learn: splitting a number across bytes, and putting it back together as `first * 256 + second`.
  - [ ] Learn: that a 2-byte number is **one** value. Neither byte means anything by itself.
  - [ ] Do: combine 2-byte and 4-byte values by hand (`00 0f`, `01 00`, `0f 02`, `ca fe ba be`).
  - [ ] Check: why do `00 0f` and `0f 00` give different numbers?

- [ ] **Day 8: Endianness (byte order)**
  - [ ] Read: the sentence in the chapter 4 introduction saying multibyte data is stored in big-endian order.
  - [ ] Learn: big-endian (big part first) vs. little-endian (small part first).
  - [ ] Learn: class files are always big-endian, but x86 and ARM CPUs store numbers little-endian.
  - [ ] Do: read the same bytes both ways (`00 01`, `00 45`, `12 34`).
  - [ ] Check: in little-endian, what number do the bytes `00 01` make?

- [ ] **Day 9: Signed and unsigned numbers**
  - [ ] Read: [JVMS §2.3](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.3) and
    [§2.3.1](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.3.1).
  - [ ] Read: [JLS §4.2.1](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.2.1).
  - [ ] Learn: unsigned (0 to 255) vs. signed (-128 to 127) readings of the same byte.
  - [ ] Learn: two's complement, using the "odometer rolling back past zero" picture.
  - [ ] Learn: Java's `byte` is always signed, so `0xCA` shows up as -54.
  - [ ] Do: in `jshell`, print `(byte) 0xCA`, `(byte) 0xFF`, and `(byte) 0x7F`, and explain each result.
  - [ ] Check: what do you get when you read the byte `ff` as signed? As unsigned?

- [ ] **Day 10: Bit operators, part 1 (AND, OR, masks)**
  - [ ] Learn: `&` (AND), `|` (OR), and `^` (XOR) one bit at a time.
  - [ ] Learn: a mask, and why `b & 0xFF` turns a signed byte back into 0 to 255.
  - [ ] Learn: bit flags (several yes/no values packed into one number). Day 30's access flags use this.
  - [ ] Do: in `jshell`, try `0xCA & 0xFF`, `((byte) 0xCA) & 0xFF`, and `0x01 | 0x08`.
  - [ ] Check: what does `& 0xFF` keep, and what does it throw away?

- [ ] **Day 11: Bit operators, part 2 (shifts)**
  - [ ] Learn: `<<` (shift left), `>>` (shift right, keeps the sign), and `>>>` (shift right, fills with zeros).
  - [ ] Learn: `x << 8` is `x * 256`, and why the shift amount counts **bits**, not bytes.
  - [ ] Learn: combining bytes with `(first << 8) | second`.
  - [ ] Do: in `jshell`, combine bytes into 2-byte and 4-byte values using shifts and OR.
  - [ ] Check: why does combining two bytes shift by 8, but combining two 2-byte values shifts by 16?

- [ ] **Day 12: Review**
  - [ ] Do: a short quiz from Claude covering Days 4 to 11.
  - [ ] Do: revisit any day whose check question still feels shaky.

## Phase 2: How the JVM runs code

- [ ] **Day 13: Virtual machines and bytecode**
  - [ ] Read: [JVMS §2.1](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.1) and
    [§2.13](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.13).
  - [ ] Learn: what a virtual machine is, and why Java compiles to bytecode instead of machine code.
  - [ ] Learn: interpreter vs. JIT compiler vs. ahead-of-time (AOT) compiler, and where Aluminum fits.
  - [ ] Check: in your own words, what does Aluminum do that a normal JVM does not?

- [ ] **Day 14: JVM data types**
  - [ ] Read: [JVMS §2.2](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.2),
    [§2.3](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.3) (skim the floating-point
    parts), [§2.3.4](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.3.4), and
    [§2.4](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.4).
  - [ ] Learn: primitive types vs. reference types, and why `boolean` mostly becomes `int` in bytecode.
  - [ ] Check: what are the JVM's integral types, and which one is unsigned?

- [ ] **Day 15: Run-time data areas**
  - [ ] Read: [JVMS §2.5](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.5) through §2.5.5.
  - [ ] Learn: the pc register, thread stacks, the heap, and the method area, as a game engine's memory map.
  - [ ] Check: where do objects live, and where do a method's local variables live?

- [ ] **Day 16: Frames, local variables, and the operand stack**
  - [ ] Read: [JVMS §2.6](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.6),
    [§2.6.1](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.6.1), and
    [§2.6.2](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.6.2).
  - [ ] Learn: a frame per method call, local variable slots, and the operand stack ("one shared pile").
  - [ ] Do: on paper, trace `add(2, 3)` (`iload_0`, `iload_1`, `iadd`, `ireturn`), drawing the stack after each
    step.
  - [ ] Check: where does `iadd` get its inputs from, and where does it put its result?

- [ ] **Day 17: Reading `javap -c`: loads, stores, and arithmetic**
  - [ ] Read: [JVMS §2.11](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.11),
    [§2.11.1](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.11.1),
    [§2.11.2](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.11.2), and
    [§2.11.3](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.11.3).
  - [ ] Read: [JVMS §3.2](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-3.html#jvms-3.2) and
    [§3.3](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-3.html#jvms-3.3).
  - [ ] Learn: why instruction names start with `i`, `l`, `f`, `d`, or `a`, and what category 1 and category 2 types
    are (`long` and `double` take two slots).
  - [ ] Do: write a method with local variables and arithmetic, compile it, and trace its `javap -c` output by hand.
  - [ ] Check: why do `long` and `double` take two local variable slots?

- [ ] **Day 18: Control flow in bytecode**
  - [ ] Read: [JVMS §2.11.7](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.11.7) and
    [§3.5](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-3.html#jvms-3.5).
  - [ ] Learn: there's no `if` or `for` in bytecode, only compares and jumps to an offset.
  - [ ] Do: compile an `if`, a `for` loop, and a `while` loop, and draw arrows for where each jump goes.
  - [ ] Check: how does a loop look in bytecode if there's no loop instruction?

- [ ] **Day 19: Objects and method calls**
  - [ ] Read: [JVMS §2.9.1](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.9.1),
    [§2.11.5](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.11.5), and
    [§2.11.8](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.11.8).
  - [ ] Read: [JVMS §3.7](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-3.html#jvms-3.7) and
    [§3.8](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-3.html#jvms-3.8).
  - [ ] Learn: `new`, `<init>`, `invokestatic`, `invokevirtual`, `invokespecial`, and `invokeinterface`.
  - [ ] Do: compile a class that creates an object and calls methods on it, and read the `javap -c` output.
  - [ ] Check: why does `Hello`'s constructor call `Object.<init>`?

- [ ] **Day 20: Names and descriptors**
  - [ ] Read: [JVMS §4.2.1](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.2.1),
    [§4.3.2](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.3.2), and
    [§4.3.3](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.3.3).
  - [ ] Learn: `java/lang/Object` vs. `java.lang.Object`, and descriptors like `I`, `J`, `[I`, `Ljava/lang/String;`,
    and `(II)I`.
  - [ ] Do: write the descriptors for 10 method signatures by hand, then check them with `javap -s`.
  - [ ] Check: what is the descriptor of `String greet(String name, int times)`?

- [ ] **Day 21: Review**
  - [ ] Do: a short quiz from Claude covering Days 13 to 20.
  - [ ] Do: trace one new method of your choice completely, from source to `javap -c`.

## Phase 3: The class file format, by hand

Use `xxd -g 1` and paper for this whole phase. ImHex comes in Phase 4, once you can do everything it does yourself.

- [ ] **Day 22: The big picture**
  - [ ] Read: [JVMS §4.1](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.1).
  - [ ] Learn: the fixed order of a class file (header, constant pool, flags, this and super class, interfaces,
    fields, methods, attributes).
  - [ ] Learn: reading `xxd` output (offset column, byte columns, text column) and jumping with `-s` and `-l`.
  - [ ] Do: mark roughly where each region of `Hello.class` starts.
  - [ ] Check: what does the offset column mean, and why is it needed?

- [ ] **Day 23: The header**
  - [ ] Learn: the magic number `cafe babe`, minor and major versions, and how major versions map to Java versions.
  - [ ] Do: compile the same class with `--release 8`, `--release 17`, and `--release 25`, and find the version bytes
    in each.
  - [ ] Check: why should a compiler reject a file with the wrong magic number instead of skipping it?

- [ ] **Day 24: The constant pool, concept**
  - [ ] Read: [JVMS §4.4](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.4) (the intro,
    before §4.4.1).
  - [ ] Learn: the pool as the class's "asset registry," and why everything refers to it by index.
  - [ ] Learn: a **tag** is an entry's kind, the **entry number** is its position and isn't stored, and nothing marks
    where one entry ends.
  - [ ] Learn: `constant_pool_count` is one more than the number of entries, and entry #0 doesn't exist.
  - [ ] Do: find where `Hello.class`'s pool starts and ends.
  - [ ] Check: why must an unknown tag be a hard error?

- [ ] **Day 25: Utf8 and Class entries**
  - [ ] Read: [JVMS §4.4.1](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.4.1) and
    [§4.4.7](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.4.7) (skip the modified UTF-8
    details for now).
  - [ ] Learn: Utf8 is the only kind with a length. A Class entry's two bytes are an **index**, not a length.
  - [ ] Do: decode every Utf8 and Class entry in `Hello.class` on paper.
  - [ ] Check: what does `07 00 0e` mean?

- [ ] **Day 26: References and NameAndType**
  - [ ] Read: [JVMS §4.4.2](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.4.2) and
    [§4.4.6](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.4.6).
  - [ ] Learn: Fieldref, Methodref, and InterfaceMethodref, and following chains of indexes.
  - [ ] Do: decode entry #1 of `Hello.class` all the way down to `java/lang/Object."<init>":()V`.
  - [ ] Check: how many hops does it take from a Methodref to the method's name text?

- [ ] **Day 27: Numbers, strings, and the two-slot rule**
  - [ ] Read: [JVMS §4.4.3](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.4.3),
    [§4.4.4](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.4.4), and
    [§4.4.5](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.4.5).
  - [ ] Learn: String vs. Utf8, Integer and Float, and why Long and Double take **two** entry numbers.
  - [ ] Do: compile a class with a big `long` constant and a string literal, and find the skipped entry number.
  - [ ] Check: if entry #5 is a Long, what number is the next entry?

- [ ] **Day 28: Modified UTF-8**
  - [ ] Read: all of [JVMS §4.4.7](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.4.7).
  - [ ] Learn: how UTF-8 stores characters in 1 to 4 bytes, and the two ways Java's "modified" version differs.
  - [ ] Do: compile a class with strings containing `é`, a null character, and an emoji, and look at their bytes.
  - [ ] Check: why can't the parser decode these strings with a plain UTF-8 decoder?

- [ ] **Day 29: The advanced entries (overview only)**
  - [ ] Read: skim [JVMS §4.4.8](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.4.8) to
    [§4.4.12](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.4.12).
  - [ ] Learn: MethodHandle, MethodType, Dynamic, InvokeDynamic, Module, and Package exist, and roughly why (lambdas
    and string concatenation use InvokeDynamic).
  - [ ] Do: compile a class with a lambda and spot the new entry kinds in `javap -v`.
  - [ ] Check: which tags exist in total? (Make a table; you'll use it on Day 43.)

- [ ] **Day 30: Access flags, this class, super class, and interfaces**
  - [ ] Read: the `access_flags` table in [JVMS §4.1](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.1).
  - [ ] Learn: access flags are bit flags (Day 10), and `this_class` and `super_class` are pool indexes.
  - [ ] Do: decode the flags of a `public final` class, an interface, and an enum.
  - [ ] Check: what are the flag bits in `0x0021`?

- [ ] **Day 31: Fields and methods**
  - [ ] Read: [JVMS §4.5](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.5) and
    [§4.6](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.6).
  - [ ] Do: decode the `field_info` and `method_info` structures of a class with one field and one method.
  - [ ] Check: where are a method's instructions, if not in `method_info` itself?

- [ ] **Day 32: Attributes**
  - [ ] Read: [JVMS §4.7](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.7) (intro and table),
    [§4.7.1](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.7.1),
    [§4.7.2](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.7.2),
    [§4.7.10](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.7.10), and
    [§4.7.12](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.7.12).
  - [ ] Learn: every attribute has a name index and a length, which is why unknown ones can be skipped. That's how
    Aluminum can read class files from future Java versions.
  - [ ] Do: decode the `SourceFile` and `LineNumberTable` attributes of `Hello.class`.
  - [ ] Check: why can an unknown attribute be skipped when an unknown pool tag cannot?

- [ ] **Day 33: The Code attribute**
  - [ ] Read: [JVMS §4.7.3](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.7.3) and
    [chapter 7](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-7.html).
  - [ ] Learn: `max_stack`, `max_locals`, the code bytes, the exception table, and nested attributes.
  - [ ] Do: find `add`'s code bytes (`1a 1b 60 ac`) and decode them using the chapter 7 table.
  - [ ] Check: what does `max_stack = 2` mean for `add`?

- [ ] **Day 34: Milestone: decode a whole class file by hand**
  - [ ] Do: account for every one of `Hello.class`'s 240 bytes on paper, from `cafe babe` to the last attribute.
  - [ ] Do: compare your notes with `javap -v -p`.
  - [ ] Check: could you now explain the class file format to another beginner?

## Phase 4: Reading class files in ImHex

- [ ] **Day 35: ImHex tour**
  - [ ] Learn: the Hex editor, Data Inspector, Pattern editor, and Pattern Data panels, and how selections connect
    them.
  - [ ] Learn: switching the Data Inspector between big-endian and little-endian.
  - [ ] Learn: ImHex numbers pool entries from `[0]`, but the JVM numbers them from `#1`.
  - [ ] Do: open `Hello.class` and check every region against your Day 34 notes.
  - [ ] Check: where does the Pattern Data table get `Class(Hello)` from, if `this_class` is only 2 bytes?

- [ ] **Day 36: Going deeper with ImHex**
  - [ ] Do: read the `match(tag)` part of `/usr/share/imhex/patterns/java_class.hexpat` and compare it with JVMS §4.4.
  - [ ] Do: open a bigger class (one with a `long` constant, a lambda, and a loop) and find the two-slot Long entry
    and the loop's backward jump.
  - [ ] Do: open a class file you've corrupted on purpose (for example, a changed magic number) and see what happens.
  - [ ] Check: which parts of the pattern would our Java parser need too?

## Phase 5: Java skills for the parser

- [ ] **Day 37: Modern Java refresher**
  - [ ] Learn: records, sealed interfaces, and pattern-matching `switch` in Java 25, and why they fit "one type per
    kind of pool entry."
  - [ ] Do: in `jshell`, model three pool entry kinds as records under a sealed interface and `switch` over them.
  - [ ] Check: what does the compiler check for you when a `switch` covers a sealed interface?

- [ ] **Day 38: Writing tests with JUnit**
  - [ ] Read: `aluminum-compiler/src/test/java/.../AluminumTest.java`.
  - [ ] Learn: test classes, `@Test`, `assertEquals`, `assertThrows`, how tests are named in this repo, and how to run
    one test with Gradle.
  - [ ] Learn: what makes a good test: one behavior per test, and both the normal case and the broken-input case.
  - [ ] Do: write a new test for `Aluminum.run(...)` yourself.
  - [ ] Check: what should a test for "reading past the end of the file" check?

- [ ] **Day 39: Designing the parser (whiteboard day)**
  - [ ] Learn: the layers 2a to 2d and why they're separate.
  - [ ] Do: together with Claude, sketch the package layout, the main types, and the error handling strategy. Record
    the results under "Decisions made" above.
  - [ ] Check: which layer should know what a pool index *means*, and which should only read numbers?

## Phase 6: Writing the class file parser (layers 2a and 2b)

- [ ] **Day 40: The exception and the reader's skeleton**
  - [ ] (Claude) Write `ClassFileException`, which reports the byte offset where a problem was found. Walk through it.
  - [ ] Do: create `ByteReader` with its fields (the bytes and the current position) and `u1()`, including the
    `& 0xFF` fix from Day 10.
  - [ ] Check: why should the reader check bounds itself instead of letting Java throw
    `ArrayIndexOutOfBoundsException`?

- [ ] **Day 41: Finishing the reader**
  - [ ] Do: write `u2()`, `u4()`, and `bytes(n)`.
  - [ ] Do: write `ByteReaderTest` yourself, covering big-endian order, signed bytes, `cafe babe`, and a truncated
    input.
  - [ ] Do: commit once the build passes.
  - [ ] Check: why is `(u1() << 8) | u1()` safe in Java? (Hint: evaluation order. This is a trap in C.)

- [ ] **Day 42: Pool entry types**
  - [ ] Do: model every pool entry kind from your Day 29 table as records under a sealed interface.
  - [ ] Check: how will you represent the unused slot after a Long or Double?

- [ ] **Day 43: Reading the pool**
  - [ ] Do: write the loop and the tag `switch`, including the two-slot rule and a hard error for unknown tags.
  - [ ] Do: write tests for at least one entry of each kind, plus an unknown tag.
  - [ ] Check: what happens to every later index if the two-slot rule is forgotten?

- [ ] **Day 44: Testing with real class files**
  - [ ] Learn: test resources, and how to load a `.class` file inside a test.
  - [ ] Do: compile small test classes into test resources and check your pool against `javap -v`.
  - [ ] Check: why test with real `javac` output as well as handmade bytes?

- [ ] **Day 45: Following references safely**
  - [ ] Do: write helpers such as "get the text of Utf8 entry N" and "get the name of Class entry N," with a clear
    error if the entry is the wrong kind or out of range.
  - [ ] Do: write tests for a bad index and a wrong-kind index.
  - [ ] Check: why check the kind at every hop?

- [ ] **Day 46: The header and the version policy**
  - [ ] Do: read and check the magic number, and read the versions.
  - [ ] Decide (with Claude): what Aluminum does with a version newer than it has seen. Record the decision.
  - [ ] Check: what's the difference between "too new to understand" and "broken"?

- [ ] **Day 47: Flags, this class, super class, and interfaces**
  - [ ] Do: parse them and resolve the class names through the pool.
  - [ ] Do: write tests, including `java/lang/Object` having no super class.

- [ ] **Day 48: Fields and methods**
  - [ ] Do: parse `field_info` and `method_info`, keeping their attributes as raw bytes for now.
  - [ ] Do: write tests against a class with several fields and methods.

- [ ] **Day 49: Attributes**
  - [ ] Do: parse attribute headers, keep unknown attributes as raw bytes, and check that lengths add up.
  - [ ] Check: what should happen if an attribute's length points past the end of the file?

- [ ] **Day 50: Modified UTF-8 decoding**
  - [ ] Decide (with Claude): write your own decoder, or use the JDK's existing modified UTF-8 support. Discuss the
    trade-offs first.
  - [ ] Do: implement the choice and test it with the strings from Day 28.

- [ ] **Day 51: Tying it together**
  - [ ] Do: create the top-level class file type and a single entry point that parses a whole file.
  - [ ] Do: parse `Hello.class` end to end in a test.

- [ ] **Day 52: The dump**
  - [ ] Do: write a readable text dump of a parsed class, in the spirit of `javap -v`.
  - [ ] Do: add a command-line option to `Aluminum` that prints the dump for a given file.
  - [ ] Check: what's the dump for, if `javap` already exists?

- [ ] **Day 53: Testing against many classes**
  - [ ] Do: run the parser on many real class files (your own and some from the JDK) and compare with `javap`.
  - [ ] Do: fix whatever breaks.

- [ ] **Day 54: Broken input**
  - [ ] Do: write tests for truncated files, a bad magic number, bad indexes, and a bad attribute length.
  - [ ] Check: does every error message say where in the file it happened?

- [ ] **Day 55: Milestone: layers 2a and 2b done**
  - [ ] Do: review the whole parser with Claude, clean up, and commit.
  - [ ] Do: update the session notes and this roadmap.

## Phase 7: Decoding bytecode (layer 2c)

- [ ] **Day 56: How instructions are encoded**
  - [ ] Read: [JVMS §6.4](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-6.html#jvms-6.4) and the entries
    for `iload`, `bipush`, `sipush`, `ldc`, `goto`, and `invokestatic` in
    [§6.5](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-6.html#jvms-6.5).
  - [ ] Learn: an opcode byte followed by 0 or more operand bytes, and how to know how many.
  - [ ] Check: how many bytes long is `sipush`? `goto`?

- [ ] **Day 57: Designing instruction types**
  - [ ] Do: design how instructions will be represented (one record per opcode, or one per shape of operands).
    Discuss the trade-offs with Claude first.

- [ ] **Day 58: Simple instructions**
  - [ ] Do: decode every instruction that has no operands or fixed-size operands.
  - [ ] Do: write the tests.

- [ ] **Day 59: Operands**
  - [ ] Learn: branch offsets are **signed** and relative to the instruction (Day 9 comes back).
  - [ ] Do: decode local indexes, constant pool indexes, and branch targets.
  - [ ] Check: how does a loop's backward jump look as a signed offset?

- [ ] **Day 60: The `wide` prefix**
  - [ ] Read: the `wide` entry in [JVMS §6.5](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-6.html#jvms-6.5).
  - [ ] Do: decode `wide` instructions and test them with a method that has more than 256 local variables.

- [ ] **Day 61: Switches**
  - [ ] Read: the `tableswitch` and `lookupswitch` entries in §6.5, and
    [JVMS §3.10](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-3.html#jvms-3.10).
  - [ ] Learn: the 0 to 3 padding bytes that align them to a 4-byte boundary.
  - [ ] Do: decode both, and test with `switch` statements that produce each one.

- [ ] **Day 62: The Code attribute and the exception table**
  - [ ] Read: [JVMS §3.12](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-3.html#jvms-3.12).
  - [ ] Do: parse the whole `Code` attribute, including the exception table.

- [ ] **Day 63: The bytecode dump**
  - [ ] Do: extend the dump to print instructions like `javap -c`, and compare on many methods.

- [ ] **Day 64: Milestone: layer 2c done**
  - [ ] Do: review, clean up, commit, and update the notes.

## Phase 8: Compiler theory and Aluminum's IR (layer 2d)

- [ ] **Day 65: What an IR is**
  - [ ] Learn: front end, middle, and back end, and why compilers translate into their own "intermediate
    representation" instead of going straight from bytecode to machine code.
  - [ ] Learn: stack-based vs. register-based code.
  - [ ] Check: what does Aluminum gain by having its own IR between bytecode and LLVM?

- [ ] **Day 66: Basic blocks**
  - [ ] Learn: basic blocks, and how to find where each one starts (jump targets, and the instruction after a jump).
  - [ ] Do: split a method with a loop into basic blocks on paper.

- [ ] **Day 67: The control flow graph**
  - [ ] Learn: successors, predecessors, and exception edges.
  - [ ] Do: draw the control flow graph of a method with an `if`, a loop, and a `try`/`catch`.

- [ ] **Day 68: From a stack to named values**
  - [ ] Read: [JVMS §4.10.2.2](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.10.2.2) (how the
    verifier tracks the stack; the same idea applies here).
  - [ ] Learn: "simulating" the operand stack at compile time so `iload_0; iload_1; iadd` becomes `v2 = add v0, v1`.
  - [ ] Do: convert three methods by hand.

- [ ] **Day 69: Where paths merge**
  - [ ] Read: [JVMS §4.7.4](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-4.html#jvms-4.7.4) (skim).
  - [ ] Learn: what happens when two paths reach the same block with different values, and what the StackMapTable
    tells us.

- [ ] **Day 70: SSA form**
  - [ ] Read: sections 1 and 2 of "Simple and Efficient Construction of Static Single Assignment Form" (Braun et al.,
    2013).
  - [ ] Learn: static single assignment, phi nodes, and block parameters as an alternative to phi nodes.
  - [ ] Do: convert a loop to SSA by hand.

- [ ] **Day 71: Category 2 values and stack tricks**
  - [ ] Read: [JVMS §2.11.6](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-2.html#jvms-2.11.6) and
    [§3.11](https://docs.oracle.com/javase/specs/jvms/se25/html/jvms-3.html#jvms-3.11).
  - [ ] Learn: why `dup2` and friends behave differently with `long` and `double`, and how the translator handles them.

- [ ] **Day 72: Designing Aluminum's IR (whiteboard day)**
  - [ ] Do: together with Claude, decide on types, values, instructions, blocks, and terminators. Record the decisions.

- [ ] **Day 73: IR data types**
  - [ ] Do: implement the IR types, with tests.

- [ ] **Day 74: Translator, part 1**
  - [ ] Do: translate straight-line code (no branches), with tests.

- [ ] **Day 75: Translator, part 2**
  - [ ] Do: translate branches, loops, and merges, with tests.

- [ ] **Day 76: The IR dump**
  - [ ] Do: write a readable text dump of the IR, and check it by eye on several methods.

- [ ] **Day 77: Milestone: compiler step 2 done**
  - [ ] Do: run the whole pipeline on many classes, review, commit, and update the notes and your TODO list.

## Phase 9: LLVM and the first native binary (compiler step 3)

This phase gets broken into smaller days when we reach it. The outline:

- [ ] **Day 78: What LLVM is**, and reading [LLVM IR](https://llvm.org/docs/LangRef.html) basics.
- [ ] **Day 79: Writing LLVM IR by hand:** `fib` in a `.ll` file, compiled with `clang`.
- [ ] **Day 80: Mapping Aluminum IR to LLVM IR:** integers and arithmetic.
- [ ] **Day 81: Mapping control flow:** blocks, branches, and phi nodes.
- [ ] **Day 82: Generating the `.ll` file** from Aluminum.
- [ ] **Day 83: Milestone:** a native binary that returns `fib(20)` as its exit code.

## Phase 10: C fundamentals (before compiler step 4)

- [ ] **Day 84: Your first C program:** compiling and running with `clang`, `main`, and `printf`.
- [ ] **Day 85: Types and sizes:** `int`, `char`, `stdint.h`, and why sizes can differ between platforms.
- [ ] **Day 86: Pointers, part 1:** addresses, `&`, `*`, and the memory model behind them.
- [ ] **Day 87: Pointers, part 2:** pointers to pointers, `NULL`, and common mistakes.
- [ ] **Day 88: Arrays and pointer arithmetic.**
- [ ] **Day 89: Strings in C:** character arrays and the null terminator.
- [ ] **Day 90: Structs and memory layout:** padding and alignment.
- [ ] **Day 91: The stack and the heap:** `malloc`, `free`, and object lifetimes.
- [ ] **Day 92: Headers and multiple files:** declarations vs. definitions, and `static`.
- [ ] **Day 93: CMake:** how `aluminum-runtime` is built and tested.
- [ ] **Day 94: Undefined behavior and AddressSanitizer:** why C bugs can be silent, and how ASan finds them.
- [ ] **Day 95: Bits and bytes in C:** endianness again, and the evaluation order trap from Day 41.
- [ ] **Day 96: The runtime's rules:** read `aluminum-runtime/AGENTS.md` and the runtime skeleton line by line.

## Phase 11: The runtime (rebuilding what was removed)

This phase gets broken into smaller days when we reach it. The outline:

- [ ] **Day 97: How objects look in memory:** headers, type information, and fields.
- [ ] **Day 98: Writing the object layout header.**
- [ ] **Day 99: What an allocator does,** and designing a simple one.
- [ ] **Day 100: Writing the allocator,** with tests under ASan.
- [ ] **Day 101: Garbage collection concepts:** roots, reachability, and mark-sweep.
- [ ] **Day 102: Writing the mark phase.**
- [ ] **Day 103: Writing the sweep phase.**
- [ ] **Day 104: Milestone:** allocator and GC tested from plain C with ASan.

## Later: compiler steps 4 to 11

These are broken into days when we get closer. The order follows the compiler TODO:

- [ ] **Step 4:** objects, fields, arrays, and virtual calls, with the GC connected.
- [ ] **Step 5:** strings and a minimal class library, ending with `System.out.println("hello")`.
- [ ] **Step 6:** exceptions.
- [ ] **Step 7:** interfaces and `invokedynamic` lowering (lambdas and string concatenation).
- [ ] **Step 8:** closed-world reachability for release builds, which is where binary size is won.
- [ ] **Step 9:** threads and safepoints.
- [ ] **Step 10:** Linux aarch64, then the iOS Simulator in CI.
- [ ] **Step 11:** compile a real application.
