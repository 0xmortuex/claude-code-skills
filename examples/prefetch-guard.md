# prefetch-guard — example

**Trigger:**

> we added magic-link login last month and now our biggest enterprise
> customer says it "never works" — the link always says expired, even
> when they click it within a few seconds of the email arriving. works
> fine for everyone else. here's the handler:
>
> ```js
> // routes/auth.js
> router.get('/auth/magic/:token', async (req, res) => {
>   const record = await db.magicTokens.findOne({ token: req.params.token });
>   if (!record || record.used || record.expiresAt < Date.now()) {
>     return res.status(400).send('This link has expired or already been used.');
>   }
>   await db.magicTokens.update(record.id, { used: true });
>   const session = await createSession(record.userId);
>   res.cookie('session', session.id).redirect('/dashboard');
> });
> ```

**Response shape:**

Step 1 traces what the first request to the link actually does:

```
Step 1: token consumption
GET /auth/magic/:token does everything in one shot: looks up the token,
marks it used, creates a real session, and redirects to /dashboard — all
on the first request this route receives, regardless of who or what sent
it. There's no step between "a GET hit this URL" and "a session now
exists for this user."
```

Step 2 checks what's gating that consumption:

```
Step 2: what would stop a scanner
Nothing. A corporate mail gateway's Safe Links/Mimecast/Proofpoint scanner
auto-visits every URL in the inbound email to check it isn't malware —
that's a GET, issued automatically, before the message reaches the
customer's inbox at all. This handler can't tell that GET apart from the
customer's own click a few seconds later: the scanner's request marks
`used: true` first, so by the time the real customer clicks, `record.used`
is already true and they get exactly the error they're reporting. "Works
fine for everyone else" fits too — only users behind a scanning mail
gateway (common at enterprise customers, rare for personal Gmail/Outlook.com)
ever see the race.
```

Step 3 checks whether other single-use links share the bug:

```
Step 3: other surfaces
Password-reset (`routes/auth.js`, /auth/reset/:token) has the identical
shape — GET marks the reset token used and immediately logs the user in.
Email verification is fine: it already renders a confirmation page on GET
and only marks the account verified when the user clicks a "Confirm"
button on that page, which POSTs separately — whoever built verification
got this right; login and reset didn't.
```

Report:

```
## prefetch-guard review: GET /auth/magic/:token, GET /auth/reset/:token

1. Both routes mark their one-time token used — and create a live session
   or apply the password reset — on the handler's response to a bare GET,
   with nothing distinguishing a mail gateway's automated prefetch from
   the real user's click (BLOCK). This is the enterprise customer's exact
   symptom: their mail gateway's link scanner (Microsoft Defender Safe
   Links and equivalents at Mimecast/Proofpoint/Barracuda all do this)
   visits the link within seconds of delivery, burns the token, and the
   real click that follows finds it already spent.

2. `/auth/verify/:token` already does this correctly — GET renders a
   confirm page, a separate POST from a "Confirm" button is what marks the
   token used — showing the fix pattern already exists in this codebase,
   just not applied to the other two routes.

Fix: change `/auth/magic/:token` and `/auth/reset/:token` so GET renders a
safe, read-only confirmation page (reading it must not consume anything),
and only a follow-up POST from a button on that page marks the token used
and creates the session/applies the reset — the same shape `/auth/verify`
already uses. A one-time code sent instead of a link (what WorkOS's own
Magic Auth and Supabase's OTP fallback both moved to specifically for this
reason) is the other standard fix if clicking through a confirm page is
worse UX than typing a code.

## Verdict: BLOCK
Every customer behind a scanning mail gateway — not an edge case, a whole
category of enterprise users — cannot log in or reset their password at
all right now. Gate token consumption behind a human action a prefetch
can't complete, on both routes, not just the one that got reported.
```
