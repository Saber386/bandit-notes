# 🏴‍☠️ Bandit Notes: Me vs. The Terminal

Welcome, traveller! These are my notes from [OverTheWire Bandit](https://overthewire.org/wargames/bandit/), a game where the treasure is a password and the dragon is a file called `-`.

> 🚨 **Spoiler alert!** Solutions ahead (but no, I haven't given you the passwords). Wrestle with each level yourself first. The "aha!" is the best part, and I'd hate to steal yours.

## The quest map

| Level | Boss fight | Weapon of choice |
|---|---|---|
| 0 | The front door | `ssh -p` |
| 0 → 1 | The polite little file | `cat` |
| 1 → 2 | ➖ The file named `-` | `<` or `./` |
| 2 → 3 | Attack of the spaces | quotes and `--` |
| 3 → 4 | The invisible file | `ls -a` |
| 4 → 5 | Ten suspects, one human | `file` |
| 5 → 6 | Needle in a haystack | `find` |
| 6 → 7 | Needle in *every* haystack | `find /` |
| 7 → 8 | The one magic word | `grep` |
| 8 → 9 | The lonely line | `sort` + `uniq` |
| 9 → 10 | Words in the noise | `strings` |

---

## Level 0: Knock knock

**Password:** `bandit0` (the game hands you this one. Enjoy it, the freebies end here.)

**The move:** `ssh -p 2220 bandit0@bandit.labs.overthewire.org`

**Loot collected:**
- `ssh user@host` gives you a shell on a faraway machine, over an encrypted connection.
- SSH normally knocks on door 22. `-p 2220` says "no, the *other* door".

## Level 0 → 1: The polite little file

**The move:** there's a `readme` sitting in the home directory. It asks to be read. So: `cat readme`

**Loot collected:**
- `pwd` = where am I? `ls` = what's here? `cd` = take me there. `cat` = show me the insides.
- Linux is picky about capitals: `readme` and `Readme` are total strangers.

## ➖ Level 1 → 2: The file named `-`

Someone named a file `-`. Just `-`. Some people want to watch the world burn.

**The move:** `cat < -` (or `cat ./-`)

**Loot collected:**
- To `cat`, a lone `-` means "listen to the keyboard". So `cat -` sits there, waiting patiently, forever. Escape with Ctrl+D or Ctrl+C.
- `< -` makes the shell open the file and hand it to `cat`.
- `./-` points to the same file in disguise, so `cat` knows it's a filename.

## Level 2 → 3: Attack of the spaces

The file is called `--spaces in this filename--`. Spaces *and* dashes. A combo attack!

**The move:** `cat < "--spaces in this filename--"` (or `cat -- "--spaces in this filename--"`)

**Loot collected:**
- The shell chops commands up at spaces, so without quotes `cat` receives a pile of confused little words.
- Quotes (`"..."` or `'...'`) glue the name together. A backslash before each space works too.
- Sneaky second trap: a name starting with `--` looks like an option. `--` means "no more options, I swear", and `./` in front also works.
- Tab completion types the awkward bits for you. Tab is your friend. Love Tab.

## Level 3 → 4: The invisible file

`ls` says there's nothing there. `ls` is lying.

**The move:** `cd inhere`, then `ls -a` to unmask the ghost, then `cat` it.

**Loot collected:**
- A name starting with `.` is hidden from a plain `ls`.
- `ls -a` shows everything, including `.` (right here) and `..` (one floor up).
- Hidden just means "not listed by default". It's a curtain, not a lock.

## Level 4 → 5: Ten suspects, one human

Ten files, `-file00` to `-file09`. Only one speaks human.

**The move:** `file ./*` to interrogate all of them. Only one confessed to being `ASCII text`. Then `cat ./-file07`.

**Loot collected:**
- `file` judges by what's inside (such as magic bytes), not by the name.
- The shell expands `*` into all the matching names *before* the command runs.
- `./` stops dash-names from being mistaken for options.
- `cat` a binary file and your terminal may start speaking alien. `reset` brings it home.

## Level 5 → 6: Needle in a haystack

**The move:** inside `inhere`, `find . -size 1033c ! -executable` coughs up `./maybehere07/.file2`

**Loot collected:**

| Spell ingredient | What it does |
|---|---|
| `find` | the sniffer dog |
| `.` | search here and everything below |
| `-size 1033c` | exactly 1033 bytes (`c` means bytes) |
| `! -executable` | NOT executable (`!` flips the test) |

- Stack up tests and a file has to pass **all** of them.
- `find` sniffs out hidden files too.
- `ls -la` shows permissions, owner, group and size. `x` means executable.
- `cat -- -file2` reads a file whose name starts with `-`.

## Level 6 → 7: Needle in *every* haystack

The file is *somewhere on the server*. No pressure.

**The move:** `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` gives exactly one path. `cat` it.

**Loot collected:**
- `/` searches the whole filesystem; `.` only searches from where you're standing.
- `-user` and `-group` filter by owner and group. It's `bandit7`, one word.
- Three streams: `0` input, `1` output, `2` errors (the complainer).
- `2>/dev/null` throws the complaints (hello, `Permission denied` ×1000) into the void.
- Total silence? Remove `2>/dev/null` and hear the complainer out.
- `>` **overwrites** a file, `<` reads from one. Never use `>` just to read, unless you enjoy heartbreak.
- `*` skips hidden files by default.
- `cd` only enters directories. In `ls -l`, a line starting with `d` is a directory and `-` is a regular file.

## Level 7 → 8: The one magic word

A huge `data.txt`, and the password sits next to the word `millionth`. Scrolling is not a strategy.

**The move:** `grep "millionth" data.txt`

**Loot collected:**
- `grep <pattern> <file>` prints only the lines that contain the pattern.
- `find` searches *for* files; `grep` searches *inside* them.
- Check the size first with `ls -la`. Big file? Don't `cat` it.
- Handy flags: `-i` (ignore case), `-n` (line numbers), `-r` (search folders too), `-v` (lines that *don't* match).

## Level 8 → 9: The lonely line

A crowd of repeated lines, and exactly one that showed up alone.

**The move:** `sort data.txt | uniq -u`

**Loot collected:**
- `|` (the pipe) feeds one command's output into the next.
- `uniq` only spots duplicates that are *next to each other*, so `sort` first.
- `uniq -u` keeps lines that appear once, `-d` the repeated ones, `-c` counts each line.
- In a `man` page, check SYNOPSIS first for the flag list. `q` to quit.

## Level 9 → 10: Words in the noise

The file is mostly binary gibberish, with a few readable words hiding behind some `=` signs.

**The move:** `strings data.txt | grep "===="`

**Loot collected:**
- `grep` on a binary file just says "binary file matches", which helps nobody.
- `strings` pulls the readable text out of a binary file.
- A more specific pattern means less noise (`====` beats `=`).
- Running `strings` on an unknown binary is a usual first step in malware analysis and CTFs.

---

 **To be continued...** more levels, more weird filenames, more tiny victories.

Made by me, with Claude helping to enhance my notes, because why not? And look at it now: so beautiful and convenient.

The game is by the brilliant folks at [OverTheWire](https://overthewire.org/). Go play it!
