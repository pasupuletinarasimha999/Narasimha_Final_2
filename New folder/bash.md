# Bash Scripting & CLI Cheat Sheet

Quick reference for shell scripting, redirection, and text-processing utilities (`sed`, `awk`, `cut`, `grep`).

---

## 1. Script Basics & Special Variables

Always start scripts with a shebang and strict mode (`set -euo pipefail`) to fail fast on errors or unset variables.

```bash
#!/bin/bash
set -euo pipefail   # exit on error, unset var, or pipe failure
set -x              # enable debug tracing (use set +x to disable)
```

```bash
chmod +x script.sh
./script.sh arg1 arg2
```

| Variable | Meaning |
| :--- | :--- |
| `$0` | Script name |
| `$1`, `$2` | Positional arguments |
| `$#` | Number of arguments |
| `$@` | All arguments as separate words (recommended) |
| `$*` | All arguments as a single string |
| `$?` | Exit status of last command (`0` = success) |
| `$$` | Current process ID (PID) |
| `$!` | PID of last background job |

---

## 2. Variables, Arrays, Input & Traps

```bash
# User input
read -rp "Enter your name: " name

# Arrays
arr=(val1 val2 val3)
echo "${arr[0]}"        # first element
echo "${arr[@]}"        # all elements
echo "${#arr[@]}"       # array length

# Cleanup trap on exit
trap 'rm -f /tmp/tempfile' EXIT
```

---

## 3. Control Flow & Functions

### Conditionals (`if`) & File/String Tests

```bash
if [[ -f "$file" && -n "$var" ]]; then
  echo "File exists and var is non-empty"
elif [[ -d "$dir" ]]; then
  echo "Directory exists"
else
  echo "Not found"
fi
```

Common flags: `-f` (file exists), `-d` (directory exists), `-z` (empty string), `-n` (non-empty), `-eq`/`-ne`/`-gt`/`-lt` (integers), `==`/`!=` (strings).

### Loops & `case`

```bash
for i in {1..5}; do
  echo "$i"
done

while read -r line; do
  echo "$line"
done < input.txt

case "$env" in
  prod)  echo "Production" ;;
  stage) echo "Staging" ;;
  *)     echo "Unknown" ;;
esac
```

### Functions

```bash
greet() {
  local user="${1:-world}"
  echo "Hello, $user"
}
greet "Alice"
```

---

## 4. Redirection & Background Jobs

| Syntax | Purpose |
| :--- | :--- |
| `cmd > out.txt` | Redirect stdout (overwrite) |
| `cmd >> out.txt` | Redirect stdout (append) |
| `cmd < in.txt` | Redirect stdin from file |
| `cmd 2> err.log` | Redirect stderr (overwrite) |
| `cmd 2>> err.log` | Redirect stderr (append) |
| `cmd &> all.log` | Redirect stdout and stderr (overwrite) |
| `cmd &>> all.log` | Redirect stdout and stderr (append) |
| `cmd > out.log 2>&1` | POSIX-safe stdout + stderr redirect |
| `cmd &` | Run command in background |

### Here-Document (`cat <<EOF`)

```bash
cat <<EOF > config.txt
Line 1
Line 2
EOF
```

---

## 5. `sed` (Stream Editor)

```bash
sed 's/old/new/' file.txt                        # replace first match per line
sed 's/old/new/g' file.txt                       # replace all matches globally
sed -i 's/old/new/g' file.txt                    # edit file in-place, -i to save the file
sed '/pattern/d' file.txt                        # delete matching lines
sed -n '/pattern/p' file.txt                     # print only matching lines, sed by default print the line to supress that we use -n
sed '1d' file.txt                                # delete first line
sed '$d' file.txt                                # delete last line
sed '5,10d' file.txt                             # delete line range 5..10
sed '/pattern/i\New line' file.txt               # insert line before match
sed '/pattern/a\New line' file.txt               # append line after match
sed '/pattern/s/old/new/g' file.txt              # replace only on matching lines
sed '/start/,/end/s/old/new/g' file.txt          # replace between two patterns
sed 's/ \+/ /g' file.txt                         # collapse multiple spaces
sed -e 's/a/b/g' -e 's/c/d/g' file.txt           # multiple expressions
```
```bash
Letter	English word	Purpose
s	Substitute	Replace text
d	Delete	Delete lines
p	Print	Print lines
i	Insert	Insert before a line
a	Append	Add after a line
g	Global	Replace all matches in a line
-i	In-place	Modify original file
-n	No automatic printing	Suppress default output
-e	Expression	Specify an editing expression
```
---

## 6. `awk` (Pattern Scanning & Column Processing)

```bash
awk '{print $1, $3}' file.txt                    # print columns 1 and 3
awk -F',' '{print $1}' file.csv                  # custom delimiter (comma)
awk '$3 > 50 {print $1, $3}' file.txt            # conditional filter
awk '/pattern/ {print $0}' file.txt              # lines matching regex
awk '!/pattern/ {print $0}' file.txt             # lines NOT matching regex
awk '/^start/ {print $0}' file.txt               # regex anchored at start
awk '$1 > 100 && $2 < 50 {print $0}' file.txt    # logical AND
awk '{sum += $2} END {print sum}' file.txt       # sum column 2
awk '{for (i=1; i<=NF; i++) print $i}' file.txt  # loop over all fields
```

---

## 7. `cut` (Extract Fields or Characters)

```bash
cut -f1 file.tsv                                 # field 1 (default tab delimiter)
cut -d',' -f1,3 file.csv                         # comma-delimited fields 1 and 3
cut -d',' -f1-3 file.csv                         # range of fields (1 to 3)
cut -d',' -f-3 file.csv                          # fields 1 to 3
cut -d',' -f3- file.csv                          # field 3 to end
cut -c1-5,10-15 file.txt                         # character ranges
cut -c-5 file.txt                                # first 5 characters
cut -c5- file.txt                                # from char 5 to end
cut -d$'\t' -f1 file.tsv                         # explicit tab delimiter
cut -d',' -f1,2 -s --output-delimiter=' ' f.csv  # skip lines without delimiter
```

---

## 8. `grep`, `find`, `sort`, `uniq`, `xargs`, `jq`

```bash
grep -rn "pattern" /path                         # recursive search with line numbers
grep -iE "err|warn" app.log                      # case-insensitive extended regex
sort file.txt | uniq -c                          # sort and count unique lines
find /path -type f -name "*.log" -mtime +7       # find .log files older than 7 days
find . -name "*.tmp" -print0 | xargs -0 rm -f    # safe bulk delete via xargs
curl -s https://api.example.com | jq '.items[]'  # parse JSON in shell
```
