---
layout: post
title:  "FriendZone"
date:   2026-12-21 12:02:28 -0500
categories: HTB-machine linux easy
tags: HTB CTF writeup dns smb lfi password-reuse python-hijack cron
---

{% raw %}
## Recon

I started with a port scan. The open ports are:

| Port | Service | Details |
|------|---------|---------|
| 21 | FTP | vsftpd |
| 22 | SSH | OpenSSH |
| 53 | DNS | BIND (zone transfer allowed) |
| 80 | HTTP | Apache |
| 139/445 | SMB | general (read), Development (read/write) |
| 443 | HTTPS | friendzone.red SSL cert |

DNS is open, and the HTTPS certificate shows the domain `friendzone.red`. Since BIND is running, I tried a zone transfer.

```bash
dig axfr friendzone.red @TARGET
```

It worked and gave us some subdomains: `administrator1.friendzone.red`, `hr` and `uploads`.

## Foothold

SMB is also open, so I checked the shares without a password. The `general` share has a file called `creds.txt`.

```bash
smbclient //TARGET/general -N
get creds.txt
```

Inside is a set of credentials: `admin:WORKWORKHhallelujah@#`. The `Development` share is writable, which will be useful later.

I used these credentials to log in at `https://administrator1.friendzone.red`. After login, the dashboard is at `/dashboard.php?pagename=`. The `pagename` parameter includes a PHP file, so it looks like an LFI.

The `Development` share is writable and I can reach it on the box at `/etc/Development/`. So I put a PHP webshell there.

```bash
smbclient //TARGET/Development -N -c 'put shell.php'
```

Then I included it through the LFI. The `.php` extension is added by the page, so I left it out of the path.

```text
pagename=/etc/Development/shell&cmd=id
```

This gave me command execution as `www-data`.

## User

From the webshell I looked around the web folder and found `/var/www/mysql_data.conf`. It has the credentials `friend:Agpyu12!0.213$`. I tried the same password for SSH, and it worked (password reuse).

```bash
ssh friend@TARGET
cat user.txt
```

## Root

On the box there is a script `/opt/server_admin/reporter.py` that runs as root from cron. It does `import os`. The file `/usr/lib/python2.7/os.py` is `-rwxrwxrwx`, so anyone can write to it. That means I can hijack the Python library.

I added code to the end of `os.py`. It copies `root.txt` to `/tmp/rf` and makes it readable.

```bash
echo 'import subprocess; subprocess.call(["cp","/root/root.txt","/tmp/rf"]); subprocess.call(["chmod","777","/tmp/rf"])' >> /usr/lib/python2.7/os.py
```

I waited about 2 minutes for the cron job to run, then read the file.

```bash
cat /tmp/rf
```

After that I cleaned up: I removed `shell.php` from the Development share, restored `os.py`, and deleted `/tmp/rf`.
{% endraw %}
