# bash-playbook

[![ShellCheck](https://github.com/yashwantsingh4115/bash-playbook/actions/workflows/shellcheck.yml/badge.svg)](https://github.com/yashwantsingh4115/bash-playbook/actions/workflows/shellcheck.yml)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Cross-platform Bash reference & ShellCheck-tested scripts for Linux and macOS — safe scripting patterns, portability fixes, text pipelines, and real-world DevOps utilities.

> **Compatibility note:** Examples work across Linux and macOS. macOS ships `/bin/bash` **3.2.57** by default (while using Zsh as the interactive login shell), so every scripting snippet below avoids Bash 4+-only syntax unless explicitly noted.

## Contents

1. [Repository Structure & Scripts](#1-repository-structure--scripts)
2. [Navigation & Command Discovery](#2-navigation--command-discovery)
3. [Files, Archives & Permissions](#3-files-archives--permissions)
4. [Text Processing & Pipelines](#4-text-processing--pipelines)
5. [Processes, Jobs & System Info](#5-processes-jobs--system-info)
6. [Networking & Remote Access](#6-networking--remote-access)
7. [Bash Scripting Fundamentals](#7-bash-scripting-fundamentals)
8. [Daily Terminal Shortcuts & Config](#8-daily-terminal-shortcuts--config)
9. [Debugging & Linting](#9-debugging--linting)
10. [Contributing & License](#10-contributing--license)

---

## 1. Repository Structure & Scripts

```text
bash-playbook/
├── .github/workflows/shellcheck.yml   # Automated CI linting on every push
├── scripts/                           # Runnable, ShellCheck-tested utilities
│   ├── strict-template.sh             # Safe starter template (logging + trap)
│   ├── sys-snapshot.sh                # OS, uptime, disk & top process summary
│   ├── log-summary.sh                 # Quick ERROR/WARN counts from log files
│   ├── backup-dir.sh                  # Date-stamped .tar.gz archive creator
│   └── port-check.sh                  # Remote host/port reachability check
├── GOTCHAS.md                         # Linux vs macOS & legacy Bash traps
├── README.md                          # Complete CLI & scripting reference
├── CONTRIBUTING.md                    # Contribution guidelines
└── LICENSE                            # CC BY 4.0
```

| Script | Purpose | Usage |
| :--- | :--- | :--- |
| `scripts/strict-template.sh` | Boilerplate for new scripts with `set -euo pipefail` and cleanup traps | `cp scripts/strict-template.sh my-script.sh` |
| `scripts/sys-snapshot.sh` | Print a quick terminal snapshot of system health | `./scripts/sys-snapshot.sh` |
| `scripts/log-summary.sh` | Count and surface `ERROR`/`WARN` lines from a log file | `./scripts/log-summary.sh app.log` |
| `scripts/backup-dir.sh` | Create a timestamped `.tar.gz` backup of a directory | `./scripts/backup-dir.sh ./project` |
| `scripts/port-check.sh` | Check whether a remote host and TCP port are reachable | `./scripts/port-check.sh example.com 443` |

---

## 2. Navigation & Command Discovery

| Command | Purpose | Example |
| :--- | :--- | :--- |
| `pwd` | Print current working directory | `pwd` |
| `cd` | Move to a directory (`cd` returns to `$HOME`, `cd -` jumps back) | `cd ~/projects` |
| `ls` | List files (`-l` long, `-a` hidden, `-h` human sizes) | `ls -lah` |
| `mkdir` | Create directories (`-p` creates missing parent folders) | `mkdir -p app/src/utils` |
| `touch` | Update timestamps or create an empty file | `touch notes.md` |
| `command -v` | Locate an executable, alias, or builtin (POSIX-safe alternative to `which`) | `command -v python3` |
| `which` | Search `$PATH` for an external command | `which git` |
| `man` | Open the manual page for a command (`q` to quit) | `man tar` |
| `export` | Inspect or export environment variables to child processes | `export APP_ENV="dev"` |
| `clear` | Clear the terminal screen (`Ctrl+L` does the same) | `clear` |

> **Tip:** Plain `mkdir a/b/c` fails if `a` or `a/b` does not exist. Always pass `-p` when creating nested folders.

---

## 3. Files, Archives & Permissions

### Viewing & Editing Files

```bash
cat config.env                   # Print file contents
cat part1.txt part2.txt > full.txt   # Merge files into a new file
head -n 20 app.log               # First 20 lines
tail -n 20 app.log               # Last 20 lines
tail -f app.log                  # Stream new lines live
less app.log                     # Scrollable viewer (arrows, /search, q to quit)
```

### Copying, Moving, Linking & Deleting

```bash
cp source.txt backup.txt         # Copy a file
cp -r assets/ assets_backup/     # Copy a directory recursively
mv old.txt new.txt               # Rename or move a file
ln -s /path/to/target link_name  # Create a symbolic link
rm temp.txt                      # Delete a file
rm -rf build/                    # Delete a directory without prompts (use carefully)
```

### Searching, Inspecting & Comparing

```bash
find . -name "*.sh"                      # Find files matching a name pattern
find . -type f -size +10M                # Find regular files larger than 10 MB
file index.html                          # Inspect file type via magic bytes
diff -u old.conf new.conf                # Show unified line-by-line diff
```

### Permissions & Ownership

Permission digits sum read (`4`), write (`2`), and execute (`1`) for **owner / group / others**:

| Mode | Symbolic | Common Use |
| :--- | :--- | :--- |
| `755` | `rwxr-xr-x` | Executable scripts and directories |
| `644` | `rw-r--r--` | Regular text files, configs, HTML/CSS |
| `600` | `rw-------` | SSH private keys and secret `.env` files |

```bash
chmod 755 deploy.sh              # Make a script executable
chmod 600 ~/.ssh/id_ed25519      # Lock down a private key
chown deploy:staff app.log       # Change owner and group
```

### Compression & Archives

```bash
tar -czf backup.tar.gz project/  # Create a gzipped archive
tar -xzf backup.tar.gz           # Extract a gzipped archive
gzip app.log                     # Compress in place -> app.log.gz
gunzip app.log.gz                # Decompress in place
gunzip -c app.log.gz | head -n 5 # Read compressed output without extracting (Linux & macOS)
```

> **Linux vs macOS:** On Linux, `zcat file.gz` prints a gzipped file directly. On macOS, `zcat` expects `.Z` extensions unless you use `gzcat file.gz` or the portable `gunzip -c file.gz`.

---

## 4. Text Processing & Pipelines

### Output

```bash
echo "Hello world"
printf 'User: %s\nStatus: %d\n' "alice" 200   # Safer and more portable than echo -ne
```

### Searching with `grep`

Prefer `grep -E` and `grep -F` over the deprecated `egrep` and `fgrep` commands (GNU `grep` 3.8+ warns that both are obsolescent).

```bash
grep -i "error" app.log                 # Case-insensitive search
grep -rn "TODO" ./src                   # Recursive search with line numbers
grep -w "root" /etc/passwd              # Match whole words only
grep -E "(ERROR|WARN)" app.log          # Extended regex match
grep -F "(ERROR|WARN)" app.log          # Literal fixed-string match (no regex parsing)
```

### Transforming & Summarizing

```bash
# Extract the 1st colon-separated field (usernames)
awk -F':' '{ print $1 }' /etc/passwd

# Select columns 1 and 3 from a CSV line
cut -d ',' -f1,3 users.csv

# Replace all spaces with hyphens (prints to stdout)
sed 's/ /-/g' notes.txt

# Replace digits with X
sed 's/[0-9]/X/g' sample.txt

# Convert lowercase to uppercase
tr 'a-z' 'A-Z' < notes.txt

# Sort, deduplicate, and count occurrences (highest first)
sort names.txt | uniq -c | sort -nr

# Number lines and wrap text to 40 columns
nl -s'. ' notes.txt
fmt -w 40 paragraph.txt

# Write output to both the terminal and a file
echo "deploy complete" | tee -a deploy.log
```

### Counting with `wc`

```bash
wc notes.txt
# Output order: <lines> <words> <bytes> notes.txt
```

* `wc -l`: line (newline) count
* `wc -w`: word count
* `wc -c`: **byte** count (default 3rd column)
* `wc -m`: **character** count (differs from bytes on multi-byte UTF-8 text)

### Batching Arguments with `xargs`

```bash
find ./logs -name "*.tmp" -print0 | xargs -0 rm -f
```

> **Portability note:** GNU `xargs` supports `-r` (`--no-run-if-empty`), while BSD/macOS `xargs` does not. When building cross-platform scripts, guard against empty input with `if [ -n "$items" ]; then ... fi`.

---

## 5. Processes, Jobs & System Info

```bash
ps aux                       # Snapshot of running processes
ps -ef                       # Full-format listing of every process
top                          # Live process viewer (q to quit)
kill 12345                   # Send SIGTERM (graceful stop) to PID 12345
kill -9 12345                # Force-kill with SIGKILL (last resort)
killall node                 # Terminate processes matching name
```

### Background Jobs

```bash
python3 -m http.server 8000 &        # Run in the background
jobs                                 # List background/stopped jobs
fg                                   # Bring most recent job to foreground
bg                                   # Resume a stopped job in background
nohup ./worker.sh > worker.log 2>&1 &  # Keep running after logout
```

### System Snapshot

```bash
df -h                        # Disk free space (human-readable)
du -sh ./node_modules        # Total size of a folder
uname -a                     # Kernel and architecture info
uptime                       # System uptime and load averages
date                         # Current date and time
whoami                       # Current username
history | grep ssh           # Search past commands
```

---

## 6. Networking & Remote Access

```bash
ssh deploy@server.example.com                # Open remote shell
ssh -p 2222 deploy@server.example.com        # Connect on a custom SSH port

scp local.tar.gz deploy@server:/var/www/     # Upload local file to remote
scp -P 2222 deploy@server:/etc/app.conf .    # Download remote file on custom port
scp -r deploy@server:/var/log/app ./logs     # Copy directory recursively

curl -fsSL https://example.com               # Fetch URL (fail on HTTP errors, follow redirects)
curl -I https://example.com                  # Fetch response headers only
wget https://example.com/archive.tar.gz      # Download a file

ping -c 4 example.com                        # Send 4 ICMP echo requests
dig example.com +short                       # Quick DNS lookup
whois example.com                            # Domain registration details
```

---

## 7. Bash Scripting Fundamentals

### Script Header (Strict Mode)

```bash
#!/usr/bin/env bash
set -euo pipefail
```

* `-e`: exit immediately if a command fails (note: `grep` returns exit code `1` when zero lines match, so append `|| true` when empty results are expected).
* `-u`: treat unset variables as errors.
* `-o pipefail`: fail a pipeline if *any* command in it fails, not just the rightmost one.

### Variables & Quoting

Always avoid spaces around `=` during assignment, and wrap expansions in double quotes to prevent word splitting and globbing bugs.

```bash
app_name="api-gateway"
echo "Starting $app_name"
```

### Indexed Arrays

```bash
services=("auth" "billing" "search")
echo "${services[0]}"       # auth
echo "${services[@]}"       # all elements
echo "${#services[@]}"      # 3 (element count)
```

*(Associative arrays with `declare -A` require Bash 4.0+ and will not work with macOS default `/bin/bash` 3.2.)*

### Parameter Expansion

```bash
echo "${ROLE:-viewer}"          # Use "viewer" if ROLE is unset or empty
echo "${ROLE:=viewer}"          # Assign "viewer" to ROLE if unset or empty, then return it
echo "${DEBUG:+enabled}"        # Return "enabled" only if DEBUG is set and non-empty
: "${API_KEY:?API_KEY missing}" # Abort with error message if unset or empty

path="/var/log/nginx/access.log"
echo "${#path}"                 # String length in characters
echo "${path#*/}"               # Strip shortest match from start -> var/log/nginx/access.log
echo "${path##*/}"              # Strip longest match from start  -> access.log
echo "${path%.*}"               # Strip shortest match from end   -> /var/log/nginx/access
echo "${path%%.*}"              # Strip longest match from end    -> /var/log/nginx/access
echo "${path/log/logs}"         # Replace first match
echo "${path//\//-}"            # Replace all matches
```

### Functions

Prefer POSIX function syntax (`name() { ... }`) and scope variables with `local`.

```bash
greet() {
  local name="${1:-world}"
  printf 'Hello, %s!\n' "$name"
}

greet "developer"
```

### Conditionals

Use `[[ ... ]]` inside Bash scripts (safer handling of spaces, `<`/`>`, and regex `=~`), or `[ ... ]` when writing POSIX `sh` scripts.

```bash
if [[ -f "$config_file" ]]; then
  echo "Found config: $config_file"
elif [[ -d "$config_file" ]]; then
  echo "Expected a file, found a directory"
else
  echo "Missing config" >&2
  exit 1
fi
```

Inside `[ ... ]`, `<` and `>` act as **file redirection** unless escaped (`\<`, `\>`), and spaces around `=` are mandatory.

| Check | Meaning |
| :--- | :--- |
| `"$a" = "$b"` / `!=` | String equality / inequality (`==` inside `[[ ]]` matches globs if right side is unquoted) |
| `-z "$s"` / `-n "$s"` | String is empty / non-empty |
| `-eq` `-ne` `-lt` `-le` `-gt` `-ge` | Integer comparisons |
| `-e "$f"` | Path exists (prefer over deprecated `-a`) |
| `-f "$f"` / `-d "$f"` | Regular file / directory |
| `-r "$f"` / `-w "$f"` / `-x "$f"` | Readable / writable / executable |
| `-s "$f"` | File exists and is non-empty |
| `"$f1" -nt "$f2"` / `-ot` | Newer than / older than |

```bash
case "${1:-start}" in
  start)   echo "Starting..." ;;
  stop)    echo "Stopping..." ;;
  restart) echo "Restarting..." ;;
  *)       echo "Usage: $0 {start|stop|restart}" >&2; exit 1 ;;
esac
```

### Loops

```bash
# List loop
for env in dev staging prod; do
  echo "Target: $env"
done

# Numeric range (Bash 3.0+)
for i in {1..5}; do
  echo "Attempt $i"
done

# C-style loop
for ((i = 0; i < 3; i++)); do
  echo "Index: $i"
done

# While loop
count=1
while ((count <= 3)); do
  echo "Count: $count"
  ((count++))
done

# Until loop
ready=0
until ((ready == 1)); do
  ready=1
done

# Safe line-by-line file reading
while IFS= read -r line; do
  printf '%s\n' "$line"
done < notes.txt
```

---

## 8. Daily Terminal Shortcuts & Config

Add persistent settings to `~/.bashrc` (Bash on Linux), `~/.bash_profile` (Bash login shell), or `~/.zshrc` (Zsh on macOS), then reload with `source ~/.bashrc` (or `source ~/.zshrc`).

### Aliases & Saved Directory Shortcuts

```bash
alias ll='ls -lah'
alias gs='git status'
export API_LOGS="$HOME/projects/api/logs"
# Usage after reload: cd "$API_LOGS"
```

### Repeat the Last Command

```bash
!!           # Re-run previous command
sudo !!      # Re-run previous command with sudo
```

### Safe Cleanup with `trap`

```bash
tmpfile="$(mktemp)"
cleanup() {
  [ -n "${tmpfile:-}" ] && rm -f "$tmpfile"
}
trap cleanup EXIT
```

### Persist Environment Variables & Personal Scripts

```bash
echo 'export EDITOR="code --wait"' >> ~/.bashrc

mkdir -p "$HOME/bin"
if [ -d "$HOME/bin" ]; then
  PATH="$HOME/bin:$PATH"
fi
```

*(Never put spaces around `=` when assigning exported variables.)*

---

## 9. Debugging & Linting

```bash
bash -n script.sh     # Syntax check only (does not execute)
bash -v script.sh     # Print lines as they are read
bash -x script.sh     # Trace commands after expansion (pair with PS4 for line numbers)
```

For catching subtle quoting, portability, and exit-code bugs before running scripts, lint with [ShellCheck](https://github.com/koalaman/shellcheck) (or paste a snippet at [shellcheck.net](https://www.shellcheck.net)):

```bash
shellcheck script.sh
```

---

## 10. Contributing & License

Pull requests and issue reports for improvements, portability fixes, or clearer examples are welcome.

* **Author:** Yashwant Singh (`yashwantsingh4115`)
* **References:** GNU Bash Reference Manual & ShellCheck documentation
* **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to share and adapt with attribution.
