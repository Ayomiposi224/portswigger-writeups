# Lab: File path traversal, traversal sequences stripped with superfluous URL-decode

**Category:** Path traversal
**Difficulty:** Practitioner

## Vulnerability
The application blocks input containing path traversal sequences,
then URL-decodes the input again before using it. That still doesn't
solve the traversal problem, because the check runs before the final
decode. An attacker can send a double-encoded string that passes the
filter, and the second decode turns it into a traversal sequence.

## How I found it
Product images were loaded through a request like
`/image?filename=image9.png`. A parameter that tells the server
which file to return is a good place to test for path traversal, so
I intercepted that request in Burp Suite. I tested
`../../../etc/passwd` and the server returned a 400 error. I tried
`....//....//....//etc/passwd`, which failed here, then URL encoding,
which also failed, and an absolute path `/etc/passwd`, which still
returned 400. After multiple trials I decided to use URL encoding
again, but with manipulation this time.

## How I exploited it
After multiple unsuccessful trials I used `hex(ord('/'))` in Python
to confirm that `/` encodes to `%2f`. I added this to the file path,
`..%2f..%2f..%2fetc/passwd`, which still didn't work. That was how
I got to know the app might be decoding my input. So I double-encoded
it and sent `..%252f..%252f..%252fetc/passwd`, which gave me access
to the `/etc/passwd` file.

This works because the app decodes the input before filtering it.
`%25` is the encoding of `%`, so the first decode turns `%252f` into
`%2f`. The filter sees no `../`, so it lets the input through. Then
the server decodes it a second time, and `%2f` becomes `/`, leaving
`../../../etc/passwd`, which the app uses to read the file.

![Burp Repeater showing /etc/passwd returned](04-path-traversal-double-encoding-burp.png)

## How to fix it
- Validate user input before using it: allow only expected
  filenames (for example, a whitelist of known image names).
- Decode the input only once, and run the validation on the final
  decoded value, not on an intermediate one.
- Resolve the final path (canonicalize it), then check that it still
  starts with the images directory before reading the file.
- Avoid passing user input to file system functions where possible,
  for example by using IDs that map to files on the server side.
