# Bandit notes

Notes from [OverTheWire Bandit](https://overthewire.org/wargames/bandit/). **Spoiler warning:** try each level yourself (i havent given the passwords) 

## Level 0: logging in

**Password:** `bandit0`

**How:** `ssh -p 2220 bandit0@bandit.labs.overthewire.org`

**Learned:**
- `ssh user@host` opens a shell on a remote machine over an encrypted connection.
- SSH uses port 22 by default. `-p 2220` picks another one.

## Level 0 → 1: reading a file

**How:** found a `readme` file in the home directory and opened it: `cat readme`

**Learned:**
- `pwd` shows where you are, `ls` lists files, `cd` changes directory, `cat` prints a file.
- Linux filenames are case-sensitive: `readme` and `Readme` are different names.

## Level 1 → 2: a file named `-`

**How:** `cat < -` (or `cat ./-`)

**Learned:**
- To `cat`, a lone `-` means "read standard input", so `cat -` just waits for typing. Ctrl+D or Ctrl+C gets out.
- `< -` makes the shell open the file and feed it to `cat` as input.
- `./-` is a path to the same file. Because it does not look like `-`, `cat` treats it as a filename.

## Level 2 → 3: spaces and leading dashes

**How:** `cat < "--spaces in this filename--"` (or `cat -- "--spaces in this filename--"`)

**Learned:**
- The shell splits a command into words at spaces, so an unquoted name reaches `cat` as several arguments.
- Quotes (`"..."` or `'...'`) keep it as one argument. A backslash before each space also works.
- There is a second problem here: a name starting with `--` looks like an option. `--` ends the options, and `./` in front of the name also works.
- Tab completion fills in awkward names with the escaping done for you.

## Level 3 → 4: hidden files

**How:** `cd inhere`, then `ls -a` to reveal the hidden file, then `cat` it.

**Learned:**
- A name starting with `.` is hidden from a normal `ls`.
- `ls -a` shows everything, including `.` (this directory) and `..` (the parent).
- Hidden only means not listed by default. It is not a security protection.

## Level 4 → 5: finding the readable file

**How:** `inhere` had 10 files, `-file00` to `-file09`. Ran `file ./*`; only one was `ASCII text`. Then `cat ./-file07`.

**Learned:**
- `file` judges a file by its contents (such as magic bytes), not its name.
- The shell expands `*` into the matching names before the command runs.
- `./` stops names starting with `-` being read as options.
- Printing a binary file can garble the terminal. `reset` fixes it.

## Level 5 → 6: searching by properties

**How:** in `inhere`, `find . -size 1033c ! -executable` gave `./maybehere07/.file2`

**Learned:**

| Part | Meaning |
|---|---|
| `find` | the command |
| `.` | where to search (this directory and everything below) |
| `-size 1033c` | exactly 1033 bytes (`c` means bytes) |
| `! -executable` | not executable (`!` negates the test) |

- Tests written one after another must all match.
- `find` includes hidden files.
- `ls -la` shows permissions, owner, group and size. `x` means executable.
- `cat -- -file2` reads a file whose name starts with `-`.

## Level 6 → 7: searching the whole system

**How:** `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` gave one path, then `cat` it.

**Learned:**
- `/` searches the whole filesystem; `.` searches from the current directory.
- `-user` and `-group` filter by owner and group. The name is one word: `bandit7`.
- Streams: `0` is input, `1` is output, `2` is errors.
- `2>/dev/null` discards errors, such as the many `Permission denied` messages.
- If a command returns nothing, remove `2>/dev/null` and read the errors.
- `>` **overwrites** a file and `<` reads from one. Never use `>` just to read.
- `*` does not match hidden files by default.
- `cd` only works on directories. In `ls -l`, a line starting with `d` is a directory and `-` is a regular file.
