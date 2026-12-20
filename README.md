# KLX soft copy

Guest download page for KLX Booth. The QR code on the booth's thank-you screen opens
`https://pnadayagme-a11y.github.io/klx-softcopy/?s=<session>&b=<Apps Script deployment id>&c=<file count>`.

The page reads the session's files from the booth owner's Google Apps Script web app
(`?list=1`, `?f=<file id>`, and POST `{action:'email'}`) with `fetch(..., {credentials:'omit'})`,
so it works for phones signed in to several Google accounts. No keys or photos are stored here.
