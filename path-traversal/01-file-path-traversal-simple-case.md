# Lab: File path traversal, simple case

**Category:** Path traversal
**Difficulty:** Apprentice

## Vulnerability
The product image feature loads files from the server using a
`filename` parameter, and the app does not validate that value. An
attacker can use `../` sequences to escape the image folder and read
any file the web server can access.

## How I found it
Product images were loaded through a request like
`/image?filename=61.jpg`. A parameter that tells the server which
file to return is a classic place to test for path traversal, so I
intercepted that request in Burp Suite.

## How I exploited it
![Burp Repeater showing /etc/passwd returned](Screenshot_2026-12-03_07-59-23.png)
I changed `61.jpg` to `../../../etc/passwd`. Each `../` moves one
directory up from the images folder, until it reaches the root
directory. The server returned the contents of `/etc/passwd`
instead of an image, and I captured the response in Burp Suite.

## How to fix it
- Validate user input before using it: allow only expected
  filenames (for example, a whitelist of known image names).
- Reject any input containing `../` or other directory-changing
  sequences.
- Better still, resolve the final file path, then check that it
  still sits inside the intended images directory before reading it.
- Avoid passing user input to file system functions where possible,
  for example by using IDs that map to files on the server side.
