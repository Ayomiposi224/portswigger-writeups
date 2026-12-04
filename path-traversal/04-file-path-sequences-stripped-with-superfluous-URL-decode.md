# Lab: File path traversal, traversal sequences stripped non-recursively

**Category:** Path traversal
**Difficulty:** Practitioner

## Vulnerability
The app stripped `../` sequences in the `filename` parameter, but this
still doesn't totally stop traversal. The app strips `../` only once and
doesn't check the result again, so an attacker can manipulate the
stripping and read any file the web server can access, such as
`/etc/passwd`.

## How I found it
Product images were loaded through a request like
`/image?filename=image9.png`. A parameter that tells the server
which file to return is a good place to test for path traversal,
so I intercepted that request in Burp Suite. I tested
`../../../etc/passwd` and the server returned a 400 error. I then tried
URL encoding, which also failed, and an absolute path `/etc/passwd`,
which worked in the previous lab, but it still returned 400. After
multiple trials I got to know the app was stripping `../` from the
input (the requested file).

## How I exploited it
Since `../` was stripped but the parameter still controlled the file
path, I used nested sequences so that the `../` would reappear after
the stripping. I changed `image9.png` to
`....//....//....//etc/passwd`, and the server returned the contents
of the file instead of an image.

This works because `....//` contains a `../` in the middle. After the
app strips that inner `../`, the remaining characters join up and the
path provided becomes `../../../etc/passwd`, which levels up to the
root and returns the content of the `/etc/passwd` file.

![Burp Repeater showing /etc/passwd returned](03-path-traversal-nested-sequences-burp.png)

## How to fix it
- Validate user input before using it: allow only expected
  filenames (for example, a whitelist of known image names).
- Stripping `../` is not enough. A non-recursive strip can be bypassed
  with nested sequences, and even recursive stripping is fragile.
  Resolve the final path (canonicalize it), then check that it still
  starts with the images directory before reading the file.
- Avoid passing user input to file system functions where possible,
  for example by using IDs that map to files on the server side.
