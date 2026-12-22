# Password Profiler

[[pico CTF 2026/general skill/General Skills|General Skills index]]

## Challenge overview

The challenge provides fictional user details, a password hash, and a local checker. The goal is to find the matching challenge password using the supplied information. It demonstrates why passwords based on personal details are predictable.

## 1. Review the challenge files

The challenge provides:

- `userinfo.txt` — profile details for the exercise
- `hash.txt` — the hash to match
- `check_password.py` — a local checker

The checker reads candidate passwords from `passwords.txt`, hashes them with SHA-1, and prints the flag format when it finds a match.

## 2. Prepare challenge candidates

The challenge hint points to CUPP, a tool for creating candidate lists from profile information. For this exercise, use only the fictional details in `userinfo.txt` and save the resulting list as `passwords.txt`, which is the filename expected by the checker.

## 3. Run the local checker

```sh
python3 check_password.py
```

When a candidate matches the supplied hash, the checker prints the flag. Keep password testing confined to the provided challenge data and local checker.
