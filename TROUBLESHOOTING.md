# Log Rotation Script Troubleshooting

## Bug 1 - Syntax Error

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

## Bug 4 - Broken Counting Logic

### Symptom
The script prints an incorrect number of archived files.

### PREDICT
I predict the count will be incorrect because `count=$count+1` does not perform arithmetic in Bash.

### RUN
Command:

`bash -x rotate_logs.sh archive logs`

Output:

`+ count=+1`

`+ count=+1+1`

`+ echo 'Archived +1+1 files'`

`Archived +1+1 files`

### EXPLAIN
My prediction was correct. Bash treated the value as text instead of performing arithmetic.

### Root Cause
The script uses `count=$count+1`, which does not perform arithmetic addition.

### Fix
Initialize the counter and use Bash arithmetic expansion to increment it.

## Bug 5 - Missing Argument Validation

### Symptom
The script continues running when the required arguments are missing.

### PREDICT
I predict the script will not show a clear usage message when the required arguments are missing.

### RUN
Command:

`bash -x rotate_logs.sh`

Output:

`+ archive_dir=`

`+ log_dir=`

`++ find '/*.log' -mtime +7`

`find: ‘/*.log’: No such file or directory`

`Archived 0 files`

Command:

`echo $?`

Output:

`0`

### EXPLAIN
My prediction was correct. The script continued running with empty arguments and returned exit code 0 even though the required arguments were missing.

### Root Cause
The script does not validate that both required arguments are provided before using them.

### Fix
Check the number of arguments before running the script. Print a usage message and exit with a non-zero status when the arguments are missing.

## Bug 6 - Missing Strict Error Handling

### Symptom
The script does not enable strict Bash error handling.

### PREDICT
I predict ShellCheck may warn that `set -euo pipefail` is missing.

### RUN
Command:

`shellcheck rotate_logs.sh`

Output:

No warnings were reported.

### EXPLAIN
My prediction was wrong. ShellCheck reported no warnings because it does not require `set -euo pipefail`. However, the script still needs strict error handling as required by the task.

### Root Cause
The script does not enable Bash strict error handling.

### Fix
Add `set -euo pipefail` near the top of the script.

## Bug 7 - Script Is Not Executable

### Symptom
The script can be run with Bash, but it cannot be executed directly.

### PREDICT
I predict `./rotate_logs.sh archive logs` will fail with a permission error because the script has 644 permissions and does not have execute permission.

### RUN
Command:

`ls -l rotate_logs.sh`

Output:

`-rw-r--r-- ... rotate_logs.sh`

Command:

`./rotate_logs.sh archive logs`

Output:

`-bash: ./rotate_logs.sh: Permission denied`

Command:

`echo $?`

Output:

`126`

### EXPLAIN
My prediction was correct. The file exists, but it cannot be executed directly because it does not have execute permission.

### Root Cause
The script has 644 permissions, so the execute permission is not enabled.

### Fix
Add execute permission to the script.
