# Piece by Piece

[[pico CTF 2026/general skill/General Skills|General Skills index]]

## Challenge overview

The challenge provides a ZIP archive split into several parts. Reassemble the parts, extract the archive with the supplied password, and read the flag from the extracted text file.

## 1. Read the instructions

Check the challenge's instructions for the part names and archive password:

```sh
cat instructions.txt
```

## 2. Reassemble the archive

Concatenate the parts in order and redirect the result into `flag.zip`:

```sh
cat part_aa part_ab part_ac part_ad part_ae > flag.zip
```

The order matters: joining the pieces in the wrong order will produce a damaged archive.

## 3. Extract the archive

Use the password from the instructions to extract the ZIP file:

```sh
unzip -P supersecret flag.zip
```

This extracts `flag.txt`.

## 4. Read the flag

```sh
cat flag.txt
```

## Flag

```text
academy{z1p_and_spl1t_f1l3s_4r3_fun_2cd7190f}
```
