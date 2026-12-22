# Printer Shares

[[pico CTF 2026/general skill/General Skills|General Skills index]]

## Challenge overview

- **Event:** picoCTF 2026
- **Category:** General Skills
- **Difficulty:** Easy

An important file was accidentally sent to a network printer. The goal is to find it on the print server. The hints recommend using SMB tools such as `smbclient`.

## 1. Check the service

Verify that the challenge host and port are reachable:

```sh
nc -vz xebec.cylabacademy.net 23644
```

Identify the service on the challenge port:

```sh
nmap -sC -sV -p 23644 xebec.cylabacademy.net
```

If host discovery prevents the scan from running, retry with `-Pn` to skip discovery:

```sh
nmap -Pn -sC -sV -p 23644 xebec.cylabacademy.net
```

The service is Samba, so the file is available over SMB.

## 2. Find the share

List the available shares without supplying a password:

```sh
smbclient -L //xebec.cylabacademy.net -p 23644 -N
```

The `shares` share is marked as public and guest-accessible.

## 3. Retrieve the file

Connect to the share:

```sh
smbclient //xebec.cylabacademy.net/shares -p 23644 -N
```

At the SMB prompt, list the files and download `flag.txt`:

```text
ls
get flag.txt
exit
```

Read the downloaded file locally to view the flag:

```sh
cat flag.txt
```
