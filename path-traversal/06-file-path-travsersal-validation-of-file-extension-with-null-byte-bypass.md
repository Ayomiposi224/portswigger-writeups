# Lab: File path traversal, validation of file extension with null byte bypass

**Category:** Path traversal
**Difficulty:** Practitioner

## Vulnerability
The application validates that the supplied filename ends with the
expected file extension. Attackers can manipulate this defence by
adding a null byte (`%00`) followed by the expected extension to the
end of a traversal path. The check sees the right ending, but the
file system treats the null byte as the end of the filename.

## How I found it
Product images were loaded through a request like
`/image?filename=image9.jpg`. From earlier discoveries, this is a
good place to exploit, so I intercepted that request in Burp Suite.
I tried a few manipulations, which were unsuccessful.

## How I exploited it
The filename parameter carried just the image name. The first thing
that came to my head was a direct `../../../etc/passwd` as in lab 1,
but it didn't work. That suggested the app was checking the file
extension, so I focused on the end of the string and used a null
byte, which made the filename look like
`../../../etc/passwd%00.jpg`.

This works because the app checks that the provided file ends with
the extension `.jpg`. Adding `%00.jpg` to the end passes that check.
The server then decodes `%00` into a null byte, and the file system
treats it as the end of the name, so `.jpg` is ignored and the
request for `../../../etc/passwd` is processed.

![Burp Repeater showing /etc/passwd returned](06-path-traversal-null-byte-burp.png)

## How to fix it
- Validate user input before using it: allow only expected
  filenames (for example, a whitelist of known image names).
- Reject input containing null bytes, and don't rely on the file
  extension as the only check.
- Resolve the final path (canonicalize it), then check that the
  resolved path still starts with the images directory before
  reading the file.
- Avoid passing user input to file system functions where possible,
  for example by using IDs that map to files on the server side.
