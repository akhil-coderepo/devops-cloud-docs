# Shell Scripting Basics for DevOps

Enough Bash to automate checks, backups, and CI hooks — interview-ready, not a full language course.

---

## 1. Shebang & permissions

```bash
#!/usr/bin/env bash
set -euo pipefail   # exit on error; unset var fail; pipe fail
```

```bash
chmod +x script.sh
./script.sh
bash script.sh
```

---

## 2. Variables & quoting

```bash
NAME="nginx"
echo "Service: ${NAME}"
echo 'Literal $NAME'          # single quotes = no expand
echo "Today: $(date +%F)"     # command substitution
readonly ENV="prod"
```

**Positional:**

```bash
# ./script.sh a b
echo "$0"   # script name
echo "$1"   # a
echo "$#"   # argc
echo "$@"   # all args
```

---

## 3. Tests & branches

```bash
if [[ -f /etc/os-release ]]; then
  echo "linux release file exists"
elif [[ -d /etc ]]; then
  echo "etc exists"
else
  echo "unexpected"
fi

[[ -z "${VAR:-}" ]] && echo "empty or unset"
[[ -n "${VAR:-}" ]] && echo "non-empty"
[[ "$a" == "$b" ]]
[[ "$n" -gt 5 ]]
```

File tests: `-f` file, `-d` dir, `-x` executable, `-w` writable.

---

## 4. Loops

```bash
for f in /var/log/*.log; do
  echo "file=$f"
done

for i in {1..3}; do echo "$i"; done

while read -r line; do
  echo "$line"
done < /etc/hosts
```

---

## 5. Functions & exit codes

```bash
greet() {
  echo "hello $1"
  return 0
}
greet world

some_cmd
echo $?        # 0 = success
```

```bash
die() { echo "ERROR: $*" >&2; exit 1; }
[[ -f config.yaml ]] || die "missing config"
```

---

## 6. Useful patterns

```bash
# Log with timestamp
log() { echo "$(date -Is) $*"; }

# Require root
[[ $(id -u) -eq 0 ]] || { echo "run as root"; exit 1; }

# Simple service check
if systemctl is-active --quiet nginx; then
  log "nginx OK"
else
  log "nginx DOWN"
  systemctl status nginx --no-pager || true
  exit 1
fi
```

Redirects: `>` overwrite, `>>` append, `2>` stderr, `&>` both, `2>&1` stderr→stdout.

---

## 7. Cron-ready script skeleton

```bash
#!/usr/bin/env bash
set -euo pipefail
LOG=/var/log/mybackup.log
exec >>"$LOG" 2>&1
echo "=== $(date -Is) start ==="
/usr/bin/tar -czf /backup/etc-$(date +%F).tgz /etc
echo "=== done ==="
```

---

## 8. Interview soundbite

> I write Bash with `set -euo pipefail`, quote variables, check exit codes, and log to `/var/log`. Scripts used from cron use absolute paths and redirections.
