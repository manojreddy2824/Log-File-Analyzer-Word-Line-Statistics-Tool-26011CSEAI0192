## What the Project Does?

`log_inspector_26011CSEAI0192.c` is a C program for inspecting log and text files using standard C file I/O (`fopen`, `fgets`, `fprintf`, and `fclose`). It performs the following operations:

1. **Count lines, words, and characters** — Reads an input log or text file line by line and counts the total number of lines, words, and characters.
2. **Search for a target keyword** — Scans the file content for a user-specified keyword (such as `ERROR` or `WARN`) and counts how many times it appears.
3. **Generate a formatted report** — Writes the summary of total lines, words, characters, and keyword matches to an output report file using `fprintf`.

To keep file handling safe and reliable, the program:
- Streams text in fixed-size buffers with `fgets` to prevent buffer overflows.
- Checks that every `fopen` call returns a non-`NULL` pointer before reading or writing.
- Handles read errors gracefully using `ferror` before writing the report.
- Calls `fclose` on both the input and output file streams across both normal and error paths to prevent resource leaks.

## How to Compile and Run

### Windows
```cmd
gcc -Wall -Wextra log_inspector_26011CSEAI0192.c -o log_inspector_26011CSEAI0192.exe
log_inspector_26011CSEAI0192.exe
macOS

gcc -Wall -Wextra log_inspector_26011CSEAI0192.c -o log_inspector_26011CSEAI0192
./log_inspector_26011CSEAI0192
Ubuntu Linux

gcc -Wall -Wextra log_inspector_26011CSEAI0192.c -o log_inspector_26011CSEAI0192
./log_inspector_26011CSEAI0192
Sample Input and Output
Assume a sample log file exists in the same folder:

2026-12-22 10:01:12 INFO Service started on port 8080
2026-12-22 10:02:45 WARN High memory usage detected (82%)
2026-12-22 10:03:10 ERROR Failed to connect to database replica
2026-12-22 10:04:01 INFO Retrying database connection...
2026-12-22 10:04:05 ERROR Connection timed out after 3000ms
2026-12-22 10:05:19 INFO Connection restored successfully
Program Execution
Enter input log file path: sample.log
Enter output report file path: report.txt
Enter target keyword to search (e.g., ERROR, WARN): ERROR
Inspection complete. Report written to 'report.txt'.
Resulting Output Files
========================================
        LOG FILE INSPECTION REPORT      
========================================
Input File       : sample.log
Target Keyword   : ERROR
Total Lines      : 6
Total Words      : 47
Total Characters : 292
Keyword Matches  : 2
========================================

