# linux-examples

My walkthrough of [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/), a wargame for learning Linux and Bash. Each level file documents the goal, the commands I used, my approach, and what I learned.

> Passwords are not published in this repo.

## Levels

| Level | Goal | Commands You May Need | Done |
|---|---|---|:---:|
| [Level 0](levels/level-00.md) | Connect to the game server `bandit.labs.overthewire.org` on port 2220 with SSH, as user `bandit0` (password `bandit0`). | `ssh` | ⬜ |
| [Level 0 → 1](levels/level-01.md) | The password is stored in a file named `readme` in the home directory. | `ls`, `cd`, `cat`, `file`, `du`, `find` | ⬜ |
| [Level 1 → 2](levels/level-02.md) | The password is stored in a file named `-` in the home directory. | `ls`, `cd`, `cat`, `file`, `du`, `find` | ⬜ |
| [Level 2 → 3](levels/level-03.md) | The password is stored in a file named `--spaces in this filename--` in the home directory. | `ls`, `cd`, `cat`, `file`, `du`, `find` | ⬜ |
| [Level 3 → 4](levels/level-04.md) | The password is stored in a hidden file inside the `inhere` directory. | `ls`, `cd`, `cat`, `file`, `du`, `find` | ⬜ |
| [Level 4 → 5](levels/level-05.md) | The password is stored in the only human-readable file inside the `inhere` directory. | `ls`, `cd`, `cat`, `file`, `du`, `find` | ⬜ |
| [Level 5 → 6](levels/level-06.md) | The password is in a file under `inhere` that is human-readable, 1033 bytes, and not executable. | `ls`, `cd`, `cat`, `file`, `du`, `find` | ⬜ |
| [Level 6 → 7](levels/level-07.md) | The password is in a file somewhere on the server owned by user `bandit7`, group `bandit6`, and 33 bytes in size. | `ls`, `cd`, `cat`, `file`, `du`, `find`, `grep` | ⬜ |
| [Level 7 → 8](levels/level-08.md) | The password is in `data.txt`, next to the word `millionth`. | `man`, `grep`, `sort`, `uniq`, `strings`, `base64`, `tr`, `tar`, `gzip`, `bzip2`, `xxd` | ⬜ |
| [Level 8 → 9](levels/level-09.md) | The password is in `data.txt` and is the only line that appears exactly once. | `grep`, `sort`, `uniq`, `strings`, `base64`, `tr`, `tar`, `gzip`, `bzip2`, `xxd` | ⬜ |
| [Level 9 → 10](levels/level-10.md) | The password is in `data.txt`, one of the few human-readable strings, preceded by several `=` characters. | `grep`, `sort`, `uniq`, `strings`, `base64`, `tr`, `tar`, `gzip`, `bzip2`, `xxd` | ⬜ |
| [Level 10 → 11](levels/level-11.md) | `data.txt` contains base64-encoded data that holds the password. | `grep`, `sort`, `uniq`, `strings`, `base64`, `tr`, `tar`, `gzip`, `bzip2`, `xxd` | ⬜ |
| [Level 11 → 12](levels/level-12.md) | `data.txt` holds the password with every letter rotated 13 positions (ROT13). | `grep`, `sort`, `uniq`, `strings`, `base64`, `tr`, `tar`, `gzip`, `bzip2`, `xxd` | ⬜ |
| [Level 12 → 13](levels/level-13.md) | `data.txt` is a hexdump of a file that has been compressed multiple times. | `grep`, `sort`, `uniq`, `strings`, `base64`, `tr`, `tar`, `gzip`, `bzip2`, `xxd`, `mkdir`, `cp`, `mv`, `file` | ⬜ |
| [Level 13 → 14](levels/level-14.md) | The password can only be read by `bandit14`; log in as that user with the provided private SSH key. | `ssh`, `scp`, `umask`, `chmod`, `cat`, `nc`, `install` | ⬜ |
| [Level 14 → 15](levels/level-15.md) | Submit the current level's password to port 30000 on localhost. | `ssh`, `telnet`, `nc`, `openssl`, `s_client`, `nmap` | ⬜ |
| [Level 15 → 16](levels/level-16.md) | Submit the current level's password to port 30001 on localhost using SSL/TLS. | `ssh`, `telnet`, `nc`, `ncat`, `socat`, `openssl`, `s_client`, `nmap`, `netstat`, `ss` | ⬜ |
| [Level 16 → 17](levels/level-17.md) | Find which port between 31000 and 32000 speaks SSL/TLS and returns credentials when given the current password. | `ssh`, `telnet`, `nc`, `ncat`, `socat`, `openssl`, `s_client`, `nmap`, `netstat`, `ss` | ⬜ |
| [Level 17 → 18](levels/level-18.md) | The password is the only line that changed between `passwords.old` and `passwords.new`. | `cat`, `grep`, `ls`, `diff` | ⬜ |
| [Level 18 → 19](levels/level-19.md) | The password is in `readme`, but `.bashrc` has been modified to log you out as soon as you connect. | `ssh`, `ls`, `cat` | ⬜ |
| [Level 19 → 20](levels/level-20.md) | Use the setuid binary in the home directory to read the next password. | None listed for this level. | ⬜ |
| [Level 20 → 21](levels/level-21.md) | A setuid binary connects to a port you choose, and returns the next password if it receives the current one. | `ssh`, `nc`, `cat`, `bash`, `screen`, `tmux`, job control (`bg`, `fg`, `jobs`, `&`, `Ctrl+Z`) | ⬜ |
| [Level 21 → 22](levels/level-22.md) | A program runs on a schedule with cron; inspect `/etc/cron.d/` to see what it does. | `cron`, `crontab`, crontab(5) (`man 5 crontab`) | ⬜ |
| [Level 22 → 23](levels/level-23.md) | Another cron job; read its script to work out where the password ends up. | `cron`, `crontab`, crontab(5) (`man 5 crontab`) | ⬜ |
| [Level 23 → 24](levels/level-24.md) | A cron job runs scripts from a folder; write your own shell script to get the password. | `chmod`, `cron`, `crontab`, crontab(5) (`man 5 crontab`) | ⬜ |
| [Level 24 → 25](levels/level-25.md) | A daemon on port 30002 returns the password when given the current password plus the correct 4-digit PIN. | None listed for this level. | ⬜ |
| [Level 25 → 26](levels/level-26.md) | Logging in as `bandit26` does not give a Bash shell; find out which shell it uses and how to escape it. | `ssh`, `cat`, `more`, `vi`, `ls`, `id`, `pwd` | ⬜ |
| [Level 26 → 27](levels/level-27.md) | From inside the restricted session, get a working shell and read the next password. | `ls` | ⬜ |
| [Level 27 → 28](levels/level-28.md) | Clone a Git repository over SSH and find the password inside it. | `git` | ⬜ |
| [Level 28 → 29](levels/level-29.md) | Clone another Git repository and look through its history to find the password. | `git` | ⬜ |
| [Level 29 → 30](levels/level-30.md) | Clone a Git repository and check its other branches for the password. | `git` | ⬜ |
| [Level 30 → 31](levels/level-31.md) | Clone a Git repository and look beyond commits and branches (for example, tags) for the password. | `git` | ⬜ |
| [Level 31 → 32](levels/level-32.md) | Clone a Git repository and push a file to it to receive the password. | `git` | ⬜ |
| [Level 32 → 33](levels/level-33.md) | Escape an "uppercase shell" that converts every command to capital letters. | See the official page. | ⬜ |

## Bash Command Reference

| Category | Command | What It Does | Example |
|---|---|---|---|
| Navigation | `pwd` | Show the current directory | `pwd` |
| Navigation | `ls` | List files (`-l` details, `-a` hidden files) | `ls -la` |
| Navigation | `cd` | Change directory | `cd ~/inhere` |
| Files | `cat` | Print a file's contents | `cat readme` |
| Files | `file` | Identify a file's type | `file ./*` |
| Files | `cp` / `mv` / `rm` | Copy, move or rename, delete | `cp a.txt b.txt` |
| Files | `mkdir` | Create a directory (`-p` for nested) | `mkdir -p /tmp/work` |
| Files | `touch` | Create an empty file | `touch notes.md` |
| Search | `find` | Find files by name, size, owner, or type | `find / -user bandit7 -size 33c 2>/dev/null` |
| Search | `grep` | Search text for a pattern | `grep millionth data.txt` |
| Text | `sort` | Sort lines | `sort data.txt` |
| Text | `uniq` | Filter repeated lines (`-u` unique only) | `sort data.txt \| uniq -u` |
| Text | `strings` | Show readable text inside a binary file | `strings data.txt` |
| Text | `head` / `tail` | Show the first or last lines of a file | `tail -n 5 log.txt` |
| Text | `wc` | Count lines, words, characters | `wc -l data.txt` |
| Text | `diff` | Compare two files line by line | `diff old.txt new.txt` |
| Text | `tr` | Translate or replace characters | `tr 'A-Za-z' 'N-ZA-Mn-za-m'` |
| Encoding | `base64` | Encode or decode base64 (`-d` decode) | `base64 -d data.txt` |
| Encoding | `xxd` | Create or reverse a hexdump (`-r` reverse) | `xxd -r data.txt out.bin` |
| Compression | `gzip` / `bzip2` / `tar` | Compress and decompress files | `tar -xf archive.tar` |
| Permissions | `chmod` | Change file permissions | `chmod +x script.sh` |
| Permissions | `id` / `whoami` | Show the current user and groups | `id` |
| Network | `ssh` | Log in to a remote server | `ssh bandit0@bandit.labs.overthewire.org -p 2220` |
| Network | `nc` | Connect to or listen on a port | `nc localhost 30000` |
| Network | `openssl s_client` | Connect to a port over SSL/TLS | `openssl s_client -connect localhost:30001` |
| Network | `nmap` | Scan for open ports | `nmap -p 31000-32000 localhost` |
| Scheduling | `cron` | Runs scheduled jobs; configs live in `/etc/cron.d/` | `cat /etc/cron.d/*` |
| Git | `git clone` / `log` / `branch` / `tag` | Copy a repo and inspect its history | `git log -p` |
| Help | `man` | Open the manual for a command | `man find` |
| Operators | `\|` `>` `>>` `2>/dev/null` | Pipe output, write, append, hide errors | `cat f \| sort > out.txt` |
