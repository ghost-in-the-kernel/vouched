<!-- Written by Suite Builder. EDIT RULES: this whole file is yours. Suite Builder wrote it once and never overwrites it. -->
# Changes by hand

What was added to the suite after it was generated, newest first, so the next person (or AI) knows
why it is there. One entry per story or fix:

```
## 2026-10-01 PROJ-123 A visitor can sign up for the newsletter
- Added HomeElements.NEWSLETTER_EMAIL_INPUT, HomeElements.SIGN_UP_BUTTON (from saved-pages/HomePage/2026-10-01-newsletter.html)
- Added HomeEnterActions.newsletterEmail(), HomeClickActions.signUp(), HomeVerifyActions.showsThanks()
- Added cases/PROJ123.java (story PROJ-123); its story file moved to stories/done/
```

## 2026-11-08 Audit: findings the crawler likely caused marked unconfirmed (one-time hand edit)
- AUDIT.md and AUDIT.html edited by hand, outside their EDIT RULES; a rebuild will undo this until Suite Builder learns it
- SITE-33 (Business Wire timeouts, one 520): major to info, marked unconfirmed, taken off "Links that need a look"
- SITE-20 (Vimeo bot challenge, SearchAtlas blocked by ORB) and SITE-21 (podcast player "network error"): major to minor, marked unconfirmed
- Totals now 3 major, 11 minor, 1 info
