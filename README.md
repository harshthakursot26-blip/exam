# SkillSwap

A responsive, no-login peer skill exchange app.

Live site: https://skillswap-2601040077.vercel.app

Open `index.html` directly in a browser or deploy this folder as a static site on Vercel, Netlify, or GitHub Pages.

## Included

- Marketplace with 16 sample offers, title/mentor search, category and level filters, and sorting.
- Four fictional demo members, each with 10 starting credits.
- Session booking with unique IDs and checks for balance, occupied/past slot, three active bookings, overlapping sessions, and own offers.
- Persistent credit wallet ledger, including booking deductions, cancellation refunds, and mentor earnings.
- Cancellation refunds: full at least two hours before start; half rounded down inside two hours.
- My Sessions with cancellation and one-time ratings; Mentor Desk with offer creation and completion after session start.
- Browser localStorage persistence and Reset demo control.
- Enrollment number 2601040077 displayed on the landing page.

## Demo

Use the member selector in the top-right to switch between Aarav, Riya, Kabir, and Maya. Bookings remain shared across demo members in the same browser so both learner and mentor flows can be shown.

## Note

AI tool used: ChatGPT. Demo state is stored in that browser's localStorage; it does not sync across browsers or devices. No account or backend is required.
