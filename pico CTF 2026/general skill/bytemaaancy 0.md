# BYTEMANCY-0

[[pico CTF 2026/general skill/General Skills|General Skills index]]

## Challenge overview

Connect to the service and send the ASCII decimal values `101`, `101`, and `101` side by side, with no spaces.

```sh
nc xebec.cylabacademy.net 15656
```

## Solution

Decimal `101` represents the lowercase letter `e` in ASCII. See [[pico CTF 2026/general skill/ASCII|ASCII]] for a reference.

So the requested input is `eee`, not `101101101`. Enter it at the service prompt:

```text
==> eee
```

This is the same ASCII-decimal idea used in [[pico CTF 2026/general skill/bytemancy|BYTEMANCY-1]], which asks for many more repetitions.

## Flag

```text
academy{pr1n74813_ch4r5_b44ec13d}
```
