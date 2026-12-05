# Lab: File path traversal, validation of start of path

**Category:** Path traversal
**Difficulty:** Practitioner

## Vulnerability
The application transmits the full file path via a request parameter
and validates that the supplied path starts with the expected folder.
Attackers can manipulate this defence by keeping the expected folder
at the start and then levelling up to the root directory to access
`/etc/passwd`.

## How I found it
Product images were loaded through a request like
`/image?filename=/var/www/images/image9.png`. From earlier
discoveries, this is a good place to exploit, so I intercepted that
request in Burp Suite. My first try worked here: I added
`../../../etc/passwd` to the `/var/www/images/` directory, and I
didn't need to try anything else.

## How I exploited it
The filename parameter carried the full path, so I knew the app was
probably checking the start of it. For path traversal, the first
manipulation I always try is `../../../etc/passwd`, added to the file
path (concatenated), which worked on my first try.

This works because the app tries to prevent traversal by making sure
the file input starts with a specific directory. I levelled up the
directory with `..`, which moves up the file system. I used
`/var/www/images/../../../etc/passwd`, which moves up to the root
directory, and then I could access the `/etc/passwd` file.

![Burp Repeater showing /etc/passwd returned](05-path-traversal-start-of-path-burp.png)

## How to fix it
- Validate user input before using it: allow only expected
  filenames (for example, a whitelist of known image names).
- Checking the start of a string is not enough. Resolve the final path
  (canonicalize it), then check that the resolved path still starts
  with the images directory before reading the file.
- Avoid passing user input to file system functions where possible,
  for example by using IDs that map to files on the server side.
