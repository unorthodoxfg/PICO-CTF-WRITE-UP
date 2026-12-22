# BYTEMANCY-1

[[pico CTF 2026/general skill/General Skills|General Skills index]]

## Challenge overview

The challenge asks us to connect to a remote service and send ASCII decimal `101` 1,751 times, with no spaces.

```text
nc foggy-cliff.picoctf.net 61465
```

The relevant part of the provided Python program is:

```python
if user_input == "\x65" * 1751:
    print(open("./flag.txt", "r").read())
```

## Understanding the input

The escape sequence `\x65` represents hexadecimal `0x65`, which is decimal `101`. In ASCII, that value represents the character `e`. See [[pico CTF 2026/general skill/ASCII|ASCII]] for a short reference.

Therefore, the program expects the character `e` repeated 1,751 times—not the digits `101` repeated 1,751 times.

## Solution

Generate the input with Python and pipe it to the service:

```sh
python3 -c 'print("e" * 1751)' | nc foggy-cliff.picoctf.net 61465
```

The service prints the flag when the input matches.

## Flag

```text
picoCTF{h0w_m4ny_e's???_be9356c0}
```
