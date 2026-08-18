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
