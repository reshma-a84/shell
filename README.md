# shell: Bash Scripting Practice

Bash scripts written while learning shell scripting. Most are exercises from a Linux shell-scripting
course (see [`Exercise-02-Creating-Local-Users-01.pdf`](Exercise-02-Creating-Local-Users-01.pdf));
`create-s3.sh` applies the same ideas to AWS.

## Scripts

| Script | What it does | Concepts |
|---|---|---|
| [`1simplebash.sh`](1simplebash.sh) | Prints text and variables | `echo`, variables, quoting |
| [`2user.sh`](2user.sh), [`2users.sh`](2users.sh) | Shows the caller's UID and username and whether they are root | `$UID`, `id -un`, `if` tests |
| [`3users.sh`](3users.sh) | Checks for a specific user and reports the exit status | String comparison, exit codes |
| [`4createuser.sh`](4createuser.sh), [`exercise2.sh`](exercise2.sh) | Creates a local Linux account from prompted input and forces a password change at first login | `read`, `useradd`, `passwd -e`, superuser checks |
| [`create-s3.sh`](create-s3.sh) | Checks for AWS CLI credentials, creates an S3 bucket and tags it with its name | Functions, AWS CLI `s3api create-bucket` / `put-bucket-tagging` |
| [`say.sh`](say.sh) | Speaks a greeting through the Mac speaker | `say` |

## Flow of `create-s3.sh`

```mermaid
flowchart LR
    A{"AWS credentials<br/>configured?"} -- no --> X[exit 1]
    A -- yes --> B[Prompt for bucket name]
    B --> C["aws s3api create-bucket"]
    C --> D["aws s3api put-bucket-tagging<br/>Name = bucket"]
```

## Notes

These are learning scripts. Hardened versions would quote every variable, use `set -euo pipefail`,
validate input before passing it to `useradd`, and avoid echoing passwords through a pipe.

---

**Reshma A.** · [github.com/reshma-a84](https://github.com/reshma-a84)
