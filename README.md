# paudyalearnings

Public site for Paudyal Earnings: homepage, privacy policy, terms, and `media/` (weekly slide images that Instagram and TikTok fetch by URL).
Served by GitHub Pages at https://drpaudyal.github.io/paudyalearnings/

## Newsletter sign-up

`signup/` is the free newsletter sign-up page (https://drpaudyal.github.io/paudyalearnings/signup/).
It stores nothing here: the browser posts the entry to a private Google Form whose responses go to a Google Sheet only the owner can see.
To connect it, fill in `FORM_ID` and the `entry.NNN` ids at the bottom of `signup/index.html`
(Google Form > ⋮ > Get pre-filled link, fill each field, copy the link: it contains `/forms/d/e/<FORM_ID>/viewform?entry.111=...`).
Until they are filled in, the page shows "Sign-up opens soon". Never commit subscriber emails to this public repo.
