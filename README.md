# Court Control PH

Static site for the Powerhouse Champions Cup 2026.

- `/` redirects to `/powerhouse/`
- `/powerhouse/` match control: schedule and scores (opens Dec 12, 2026, Manila time)
- `/powerhouse/protest/` category protest page, which links to the Cognito form (window Dec 4–7, 2026, Manila time)
- `/powerhouse/participants/` final registered pairs by division
- `/powerhouse/data/matches.json` schedule data (replace the sample entry with the real schedule)
- `/powerhouse/data/participants.json` participant list

## Before launch
1. Add `powerhouse/logo.png` (tournament logo) and `powerhouse/club-logo.png` (club logo) to the repo.
2. Confirm the Cognito protest form is published and that its address matches the button link in `powerhouse/protest/index.html`.
3. Replace the sample entry in `powerhouse/data/matches.json` once the schedule is built.

## Deploy on GitHub Pages
1. Create a GitHub repo and push these files to the `main` branch.
2. Repo Settings > Pages > Source: Deploy from branch `main`, folder `/ (root)`.
3. Repo Settings > Pages > Custom domain: `courtcontrolph.com` (the `CNAME` file already contains it).
4. At your domain registrar, add the DNS records GitHub Pages lists for the apex domain, and enable HTTPS once it is available.

## Notes
- The match control and protest pages check the date in the visitor's browser. They are display gates, not security. The Cognito form enforces its own Dec 4–7 window.
- Live scores work by editing `matches.json` and pushing a commit. For real-time updates during matches, consider moving the data to a Google Sheet or a small database later.
