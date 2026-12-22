# MY GIT

[[pico CTF 2026/general skill/General Skills|General Skills index]]

## Challenge overview

The challenge uses a custom Git server. To retrieve the flag, push a file named `flag.txt` in a commit authored as `root <root@picoctf>`.

## 1. Clone the repository

Clone the challenge repository and enter the password supplied by the challenge when prompted:

```sh
git clone ssh://git@foggy-cliff.picoctf.net:59249/git/challenge.git
cd challenge
```

## 2. Read the instructions

Inspect the repository:

```sh
ls
cat README.md
```

The README says:

> Only `flag.txt` pushed by `root:root@picoctf` will be updated with the flag.

This identifies the required commit identity and filename.

## 3. Set the Git identity

Configure the identity for this repository:

```sh
git config user.name "root"
git config user.email "root@picoctf"
```

Confirm the values if needed:

```sh
git config user.name
git config user.email
```

The output should be `root` and `root@picoctf`, respectively.

## 4. Create and commit `flag.txt`

Create the file, stage it, and commit it:

```sh
echo "requesting flag" > flag.txt
git add flag.txt
git commit -m "push flag as root"
```

## 5. Push the commit

The challenge repository uses the `master` branch:

```sh
git push origin master
```

Enter the challenge password if prompted. The server checks the commit author and returns the flag when both the identity and filename match.

## Flag

```text
picoCTF{1mp3rs0n4t4_g17_345y_220a9833}
```
