# Log Rotation Script Troubleshooting

## Bug 1 - Syntax Error
## Bug 2 - Unsafe File Iteration

### Symptom
The script fails when a log filename contains a space.

### PREDICT
I predict the script will fail on "old file.log" because it uses `ls` with command substitution. The filename may be split into separate words.

### RUN
Command:

`bash -x rotate_logs.sh archive logs`

Output:

`find: 'logs/old': No such file or directory`

`find: 'file.log': No such file or directory`

### EXPLAIN
My prediction was correct. The filename `old file.log` was split into `logs/old` and `file.log`.

### Root Cause
The script uses `$(ls ...)` for file iteration. A filename containing spaces can be split into multiple words.

### Fix
Use a shell glob directly instead of `ls`.

### Symptom
The script cannot be parsed correctly by Bash.

### PREDICT
I predict `bash -n rotate_logs.sh` will report a syntax error because several commands are joined together without proper line breaks or separators.

### RUN
Command:

`bash -n rotate_logs.sh`

Output:

`rotate_logs.sh: line 4: syntax error near unexpected token 'do'`

`rotate_logs.sh: line 4: 'log_dir=$2for f in $(ls $log_dir/*.log); do'`

### EXPLAIN
My prediction was correct. Bash found a syntax error on line 4 because the `log_dir` assignment and the `for` loop were joined together.

### Root Cause
Multiple Bash commands were joined together without proper line breaks or separators.

### Fix
Separate the joined commands into valid Bash statements.

## Bug 3 - Unquoted Variables

### Symptom
The script fails when a log filename contains a space.

### PREDICT
I predict the script will still fail on "old file.log" because `$f` is not quoted when it is passed to `find`.

### RUN
Command:

`bash -x rotate_logs.sh archive logs`

Output:

`++ find logs/old file.log -mtime +7`

`find: 'logs/old': No such file or directory`

`find: 'file.log': No such file or directory`

### EXPLAIN
My prediction was correct. The loop now finds the full filename, but the unquoted `$f` is split into separate arguments when passed to `find`.

### Root Cause
Variables containing file paths are not quoted.

### Fix
Quote variables when they are used as file paths.
