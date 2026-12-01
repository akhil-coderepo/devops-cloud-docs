# Linux Editors — `cat`, `vi` / `vim`, `nano`

Day-to-day file view and edit for DevOps. Pick the tool by job size, then practice the exit keys (interviews love that).

---

## When to use which

| Tool | Role | Best for |
|------|------|----------|
| **`cat`** | Viewer / concatenator (not a real editor) | Short files, print to screen, join files, quick peek |
| **`nano`** | Simple full-screen editor | Beginners, fast one-off edits on a server |
| **`vi` / `vim`** | Modal power editor | Always available on minimal images; scripts, large edits, muscle memory |

Also useful (view-only): `less`, `more`, `head`, `tail` — see [commands.md](./commands.md).

---

## 1. `cat` — concatenate / print files

**Use case:** Dump file contents, create small files, combine files, feed pipelines.

```bash
cat /etc/hostname
cat file1.txt file2.txt              # print both
cat file1.txt file2.txt > merged.txt # join into one file
cat >> notes.txt                     # type lines, Ctrl+D to end (append)
cat > newfile.txt                    # create/overwrite from stdin, Ctrl+D
cat -n script.sh                     # show line numbers
cat -A file.txt                      # show non-printing chars (tabs, CRLF clues)
```

**Not for:** Huge logs (use `less` / `tail`). Editing mid-file (use `nano` / `vim`).

**Interview line:** `cat` reads; it does not navigate or search like an editor.

---

## 2. `nano` — friendly editor

**Install (if missing):**

```bash
sudo apt install -y nano      # Debian/Ubuntu
sudo dnf install -y nano      # RHEL-like
```

**Open / create:**

```bash
nano /etc/hosts
sudo nano /etc/ssh/sshd_config
nano ~/todo.txt
```

### Essential shortcuts (bottom of screen shows `^` = Ctrl)

| Keys | Action |
|------|--------|
| `Ctrl+O` then Enter | Save (Write Out) |
| `Ctrl+X` | Exit (prompts if unsaved) |
| `Ctrl+W` | Search |
| `Ctrl+\` | Search and replace |
| `Ctrl+K` | Cut line |
| `Ctrl+U` | Paste |
| `Ctrl+G` | Help |
| `Ctrl+C` | Cursor position |

**Use case:** Edit `sshd_config`, cloud-init notes, or a unit drop-in when you want zero modal learning curve.

**Gotcha:** On some systems `nano` opens with soft-wrap; for configs prefer exact lines. Use `nano -w file` to disable wrap.

---

## 3. `vi` / `vim` — modal editor

Most servers ship **`vi`** or **`vim`**. Same core model: **Normal** (commands) vs **Insert** (typing).

```bash
vi /etc/fstab
vim nginx.conf
sudo vim /etc/sudoers.d/alice   # prefer visudo for sudoers
vim +120 big.log                # open at line 120
```

### Modes (must memorize)

```text
Normal  --i / a / o-->  Insert  --Esc-->  Normal
Normal  --:-->  Command-line (:w :q :wq)
```

| Enter Insert | Meaning |
|--------------|---------|
| `i` | insert before cursor |
| `a` | append after cursor |
| `o` | new line below |
| `O` | new line above |
| `R` | replace mode |
| `Esc` | back to Normal |

### Save / quit (from Normal, type `:`)

| Command | Action |
|---------|--------|
| `:w` | write (save) |
| `:q` | quit |
| `:wq` or `:x` | save and quit |
| `ZZ` | save and quit (Normal mode) |
| `:q!` | quit **without** saving |
| `:w!` | force write (if permissions allow) |
| `:wq!` | force save + quit |

### Navigation (Normal)

| Key | Action |
|-----|--------|
| `h` `j` `k` `l` | left / down / up / right |
| `0` / `$` | start / end of line |
| `gg` / `G` | top / bottom of file |
| `Ctrl+f` / `Ctrl+b` | page forward / back |
| `:n` | go to line `n` (e.g. `:42`) |
| `w` / `b` | next / previous word |

### Edit (Normal)

| Key | Action |
|-----|--------|
| `x` | delete character |
| `dd` | delete line |
| `yy` | yank (copy) line |
| `p` | paste after |
| `u` | undo |
| `Ctrl+r` | redo |
| `dw` / `d$` | delete word / to end of line |
| `cc` | change (delete) line and enter Insert |

### Search / replace

```text
/pattern     search forward (n = next, N = previous)
?pattern     search backward
:%s/old/new/g     replace all in file
:set number       show line numbers
:set paste        safer paste from terminal
```

**Use case:** Edit configs on a minimal AMI with no `nano`; fix one line in `fstab`; survive “how do you exit vim?” in interviews.

**Install full vim (optional):**

```bash
sudo apt install -y vim
```

---

## 4. Side-by-side workflow examples

### Quick peek then edit

```bash
cat /etc/hostname
sudo hostnamectl set-hostname app01
# or edit a config:
sudo nano /etc/hosts
# same job in vim:
sudo vim /etc/hosts
```

### Create a small script

```bash
cat > ~/hello.sh <<'EOF'
#!/bin/bash
echo "hello"
EOF
chmod +x ~/hello.sh
```

Or open `nano ~/hello.sh` / `vim ~/hello.sh` and type the same content.

### Stuck in vim?

1. Press `Esc`  
2. Type `:q!`  
3. Press Enter  

---

## 5. Related commands

| Command | Use case |
|---------|----------|
| `less file` | Scroll large files (`q` to quit) |
| `head` / `tail -f` | Start/end of file; follow logs |
| `sudo -e file` / `sudoedit` | Edit as root via `$EDITOR` safely |
| `update-alternatives --config editor` | Set default editor (Debian/Ubuntu) |
| `export EDITOR=vim` | Default for `crontab -e`, `visudo`, git |

```bash
echo 'export EDITOR=vim' >> ~/.bashrc
source ~/.bashrc
sudo update-alternatives --config editor
```

---

## 6. Interview soundbites

> **`cat`** prints or concatenates; I use it for short files and heredocs, not for editing.  
> **`nano`** is Ctrl-based (`Ctrl+O` save, `Ctrl+X` exit) — fastest for juniors on a bastion.  
> **`vi`/`vim`** is modal: `i` to insert, `Esc` then `:wq` to save-quit, `:q!` to abandon — available on almost every Linux image.
