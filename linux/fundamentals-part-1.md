# Linux Fundamentals Part 1 (TryHackMe)

## Goal
Learned to run some of the first essential commands on an interactive terminal.

## Commands I practised

| Command | What it does | My example |
|---|---|---|
| `whoami` | Shows which user I am | `whoami` |
| `echo` | Prints the text I give it | `echo hello` |
| `pwd` | Shows the folder I am in | `pwd` |
| `ls` | Lists what is in a folder | `ls` |
| `cd` | Moves to another folder | `cd practice` |
| `cat` | Shows the contents of a file | `cat notes.txt` |
| `find` | Searches for files by name | `find -name passwords.txt` |
| `grep` | Searches for text inside a file | `grep "password123" passwords.txt` |

## Operators

| Operator | What it does | My example |
|---|---|---|
| `&` | Runs a command in the background | `sleep 10 &` |
| `&&` | Runs the second command only if the first succeeds | `mkdir test && cd test` |
| `>` | Sends output to a file and overwrites it | `echo hi > notes.txt` |
| `>>` | Adds output to the end of a file | `echo bye >> notes.txt` |

## What I did
1. Made a practice folder with 'mkdir practice' and went into it with 'cd practice'.
2. Created a file with 'echo "login error" > test.log'.
3. Searched it with 'grep "error" test.log', which showed the line 'login error'.

## Learned
- One new thing: '>' replaces a file's contents, while '>>' adds to the end.
- One thing still unclear: when to use 'find' and when to use 'grep'.
