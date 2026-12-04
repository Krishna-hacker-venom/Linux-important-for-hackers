# Bash Notes: Redirection, Pipes, and `xargs`

## Table of Contents

- [What is Redirection?](#what-is-redirection)
- [What is a Pipe?](#what-is-a-pipe)
- [Using the `xargs` Command](#using-the-xargs-command)
- [Quick Reference](#quick-reference)

---

## What is Redirection?

Normally, a command prints its output to the screen. **Redirection** lets you send that output somewhere else, like a file.

You can also make a command **read its input from a file** instead of the keyboard.

| Operator | Meaning |
|----------|---------|
| `>`  | Write output to a file (**replaces** the file) |
| `>>` | Add output to the **end** of a file |
| `<`  | Read input from a file |
| `2>` | Write **error messages** to a file |

### `>` Overwrite a file

```bash
echo "Hello, World" > greeting.txt
cat greeting.txt
```

Output:

```text
Hello, World
```

> **Warning:** If `greeting.txt` already exists, `>` replaces its contents.

```bash
echo "Second line" > greeting.txt
cat greeting.txt
```

Output:

```text
Second line
```

### `>>` Append to a file

```bash
echo "Line 1" > notes.txt
echo "Line 2" >> notes.txt
echo "Line 3" >> notes.txt
cat notes.txt
```

Output:

```text
Line 1
Line 2
Line 3
```

Save a directory listing to a file:

```bash
ls -l > files.txt
```

### `<` Read input from a file

```bash
sort < names.txt
```

This sorts the lines of `names.txt` instead of waiting for keyboard input.

Count the lines in a file:

```bash
wc -l < notes.txt
```

Output:

```text
3
```

### `2>` Redirect error messages

Errors (stderr) are separate from normal output (stdout). `2>` sends only the errors to a file.

```bash
ls missing_folder 2> errors.txt
cat errors.txt
```

Output:

```text
ls: cannot access 'missing_folder': No such file or directory
```

Append errors instead of replacing the file:

```bash
ls missing_folder 2>> errors.txt
```

### Combining redirections

Send normal output and errors to **different** files:

```bash
find / -name "*.conf" > found.txt 2> errors.txt
```

Send both to the **same** file:

```bash
find / -name "*.conf" > all_output.txt 2>&1
```

Throw away errors completely:

```bash
find / -name "*.conf" 2> /dev/null
```

---

## What is a Pipe?

A **pipe** (`|`) sends the output of one command directly into the next command.

This lets you combine small, simple commands to do bigger jobs. It is one of the most useful features of Bash.

```text
command1 | command2 | command3
```

### Examples

Page through a long listing:

```bash
ls -l /etc | less
```

Count how many files are in a directory:

```bash
ls | wc -l
```

Find a specific line of output:

```bash
ps aux | grep ssh
```

Show only the first 5 results:

```bash
ls -l | head -n 5
```

### Chaining several commands

Count how many times each word appears in a file, and show the top 3:

```bash
cat words.txt | sort | uniq -c | sort -nr | head -n 3
```

How it works:

1. `cat words.txt` prints the file
2. `sort` puts the lines in order
3. `uniq -c` counts repeated lines
4. `sort -nr` sorts by count, highest first
5. `head -n 3` keeps the top 3

### Pipes with redirection

Save the result of a pipeline to a file:

```bash
ls -l | grep ".txt" > text_files.txt
```

### Redirection vs Pipe

| | Redirection | Pipe |
|---|---|---|
| Connects | A command and a **file** | A command and **another command** |
| Example | `ls > out.txt` | `ls \| wc -l` |

---

## Using the `xargs` Command

Some commands, like `rm`, `touch` and `echo`, **do not read from a pipe**. They need their arguments on the command line.

The `xargs` command solves this. It **reads items from its input and adds them as arguments** to another command.

### Why a pipe alone doesn't work

```bash
echo "file1.txt file2.txt" | rm
```

`rm` ignores piped input, so this does not delete anything.

### With `xargs`

```bash
echo "file1.txt file2.txt" | xargs rm
```

`xargs` turns the input into arguments, so this runs:

```bash
rm file1.txt file2.txt
```

### Examples

Create several files at once:

```bash
echo "a.txt b.txt c.txt" | xargs touch
```

Delete all `.log` files found by `find`:

```bash
find . -name "*.log" | xargs rm
```

Handle filenames with spaces safely (use `-print0` and `-0` together):

```bash
find . -name "*.log" -print0 | xargs -0 rm
```

Read the list of files from a text file:

```bash
cat filelist.txt | xargs touch
```

### Useful `xargs` options

| Option | Meaning | Example |
|--------|---------|---------|
| `-n 1` | Use 1 argument per command run | `echo "a b c" \| xargs -n 1 echo` |
| `-I {}` | Replace `{}` with each input item | `ls *.txt \| xargs -I {} cp {} backup/` |
| `-p` | Ask for confirmation before each run | `ls *.tmp \| xargs -p rm` |
| `-0` | Input items are separated by null characters | `find . -print0 \| xargs -0 ls -l` |

Example with `-n 1`:

```bash
echo "a b c" | xargs -n 1 echo
```

Output:

```text
a
b
c
```

Example with `-I {}`:

```bash
mkdir backup
ls *.txt | xargs -I {} cp {} backup/
```

> **Tip:** Run the command without `rm` first (for example `find . -name "*.log"`) to check what will be affected before deleting.

---

## Quick Reference

| Symbol | Name | Purpose | Example |
|--------|------|---------|---------|
| `>` | Redirect (overwrite) | Write output to a file | `ls > list.txt` |
| `>>` | Redirect (append) | Add output to a file | `date >> log.txt` |
| `<` | Input redirect | Read input from a file | `sort < names.txt` |
| `2>` | Error redirect | Write errors to a file | `ls bad 2> err.txt` |
| `\|` | Pipe | Send output to another command | `ls \| wc -l` |
| `xargs` | Argument builder | Turn input into arguments | `find . -name "*.tmp" \| xargs rm` |
