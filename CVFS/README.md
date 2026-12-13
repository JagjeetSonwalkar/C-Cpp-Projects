# CVFS — Customised Virtual File System (C++)

A shell-style program that simulates how an OS file system works in memory. The disk model has a Super Block, an Inode list (linked) and Data Blocks; the Boot Block is omitted because the OS is already running.

## Limits
50 files max (`MAXINODE`) · 2048 bytes per file · regular files and directories · READ/WRITE permissions

## Commands
`create` `open` `close` `closeall` `read` `write` `truncate` `lseek` `ls` `stat` `fstat` `rm` `man` `help` `cls` `exit`

## Concepts
Inodes and file tables · file descriptors · offset handling · permission checks · command parsing with `strcmp`

## Build
```bash
g++ CVFS.cpp -o cvfs && ./cvfs
```
(Uses `unistd.h`; on Windows use MinGW/WSL or switch to `io.h`.)
