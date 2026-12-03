# Lab: File path traversal, traversal sequences blocked with absolute path bypass

**Category:** Path traversal
**Difficulty:** Practitioner

## Vulnerability
The product image feature loads files from the server using a
`filename` parameter, and the app does not validate that value. The app blocks ../ sequences but still accepts absolute paths. so it prevent an
attacker from using `../` sequences to escape the image folder but an absolute file path can still be use to read the content of the /etc/passswd file as an abssolute path

## How I found it
Product images were loaded through a request like
`/image?filename=61.jpg`. A parameter that tells the server which
file to return is a classic place to test for path traversal, so I
intercepted that request in Burp Suite.

## How I exploited it
![Burp Repeater showing /etc/passwd returned](Screenshot_2026-12-03_09-05-47.png)
I tried ../../../etc/passwd which return page not found error(400) then tried multiple series of url 
encoding for example %2e%2e%2f , after tring  things 
i notice the url expect absolute file part from the lab description, then i changed the 'image9.png' to '/etc/passwd'
The server returned the contents of `/etc/passwd`
instead of an image, and I captured the response in Burp Suite.

## How to fix it
- Validate user input before using it: allow only expected
  filenames (for example, a whitelist of known image names).
- Better still, resolve the final file path, then check that it
  still sits inside the intended images directory before reading it.
- Avoid passing user input to file system functions where possible,
  for example by using IDs that map to files on the server side.
