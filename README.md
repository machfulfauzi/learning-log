# learning-log

My daily Linux, Cloud, and DevOps learning log.

### Day 8 - Jan 2, 2027
- Drilled text processing in WSL2: `cut` to pull fields (`-d`, `-f`), `tr` to swap commas for spaces, and `sort` with `-n` and `-r`, which showed me how numeric order differs from alphabetical.
- Figured out why `uniq` needs `sort` first, used `uniq -d` to spot repeated lines, and counted non-matching lines with `grep -cv`.
- Switched to "1 command = 1 micro-drill" so the logic and muscle memory actually stick.

### Day 7 - Jan 1, 2027
- Practiced basic file operations in WSL2 with `cp`, `mv`, and `rm`.
- Used wildcards (`*`, `?`) to match multiple files and brace expansion (`{}`) to create several at once.
- Learned to be careful with `rm -rf`: it deletes without asking, and there's no undo.

### Day 6 - Dec 30, 2026
- Read Ch. 0–2 of *Linux Fundamentals v2: Zero to Langkah 1*: WSL2 setup, terminal vs. shell, filesystem navigation.
- Did the matching labs: built a practice sandbox, looked up flags in the man pages, practiced paths and file type checks.
- Next: Ch. 3 (files, wildcards, text).

### Day 5 - Dec 28, 2026
- Theory only today.
- Watched LabEx's Linux Journey 01 (*Getting Started with Linux*) and 02 (*Command Line for Beginners*).

### Day 4 - Dec 26, 2026
- Finished LabEx labs on permissions (`chmod`), ownership (`chown`), and user management.
- Key takeaway: octal modes control file access, and user admin needs `sudo`.
- Next: final Quick Start with Linux challenge, then Linux for Noobs.

### Day 3 - Dec 23, 2026
- Finished LabEx labs 4–6: managing files and directories, reading and comparing files.
- Practiced `mkdir`, `cp`, `mv`, `rm`, `cat`, `diff`.
- Next: permissions and ownership.

### Day 2 - Dec 22, 2026
- Started LabEx's Quick Start with Linux, finished labs 1–3.
- Covered navigation (`pwd`, `cd`, `ls`), user/group info (`id`, `groups`), and basic file ops.
- Next: directories and file comparison.

### Day 1 - Dec 19, 2026
- Set up Python, VS Code, Git, and WSL2 on Windows 10.
- Cloned my `learning-log` repo and opened it in VS Code.
- Ready for Phase 0.