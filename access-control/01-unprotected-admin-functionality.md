# Lab: Unprotected admin functionality

**Category:** Access control
**Difficulty:** Apprentice

## Vulnerability
The app has an unprotected admin panel. The server never checks that
the user is logged in as an admin before serving the page, so
attackers can reach it through an exposed admin URL and gain access
to the app, even performing destructive actions like deleting user
accounts.

## How I found it
I needed to know the URL of the admin page. It wasn't linked in the
app, so I guessed that it might be revealed in a public file, and
that appending a few paths to the home URL could give me what I
wanted. I tried `/robots.txt`, and it worked.

## How I exploited it
I intercepted the request in Burp Suite and appended `/robots.txt`
to the home URL so I could see the hidden file paths available in
the app. There I found `Disallow: /administrator-panel`. I then
appended `/administrator-panel` to the home URL to access the admin
page, and went ahead to delete the user `carlos`.

This works because the admin page was only hidden, not protected.
The server serves it to anyone who requests the URL.

![Burp showing the admin panel response](01-access-control-unprotected-admin-burp.png)

## How to fix it
- Enforce access control on the server: check that the user is
  authenticated and has the admin role on every request to the admin
  panel.
- Don't rely on hiding a URL. `robots.txt` is public, so listing the
  admin path there only advertises it to attackers.
- Deny by default, so pages are restricted unless access is
  explicitly granted.
