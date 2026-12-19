<div>
  <h1>Headers</h1>
</div>

---

## What are HTTP Headers?

HTTP headers are a way to let the client or the server pass additional informations in requests or responses. Think about little instructions for the browser. When you visit a website, the browser asks the server "give me this page". The server sends back the page, but it can also attach little instructions for your browser.

- "Only accept scripts from me, not from strangers"
- "Never talk to this site without encryption"
- "Don't let other websites frame this page inside theirs"

## Security Headers

They are several helpful security headers. Main ones are the following:

### Content-Security-Policy (CSP)

Probably one of the most important. It basically prevent cross-site scripting (XSS). It whitelists what sources of content (scripts, styles, images, frames) the browser may load.

```
Content-Security-Policy: TODO
```

### Cookies

I think this the second most import header to setup. This one prevent attacks like CSRF. Technically it's the attributes rather than the header that is important. There is three attributes to setup. Secure, HttpOnly and SameSite.

- **Secure**: The cookie is only sent over HTTPS. So if an attacker is on the same network as you (like on public Wi-Fi), they can't see or steal the cookie.
- **HttpOnly**: The cookie can't be read by JavaScript running in the browser. This protect from OOB XSS attacks where an attacker injects malicious scripts into a page to steal cookies.
- **SameSite**: Controls when the cookie is sent along with requests coming from other websites. That's how it prevents CSRF attacks.
- - `Strict`: cookie never sent from other sites (safest, but can be annoying)
- - `Lax`: cookie sent only for simple top-level navigation (like clicking a link), which blocks most CSRF. This is the usual default.
- - `None`: cookie always sent, even cross-site (requires Secure)

Using all three together is the standard recommended setup.
