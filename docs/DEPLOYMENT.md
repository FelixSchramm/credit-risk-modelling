# Deployment on Streamlit Community Cloud (#38)

The app is prepared for deployment (readiness checks, 390 px chart fixes and
README screenshots in PR #61). The deployment itself needs the user's
Streamlit Community Cloud account. Issue #38 stays open until the app is live.

## Checklist (about 5 minutes)

1. Open https://share.streamlit.io and click "Continue with GitHub" (sign in
   with the account that owns `FelixSchramm/credit-risk-modelling`; authorise
   Streamlit if GitHub asks, the repository is public).
2. Click "Create app", then "Deploy a public app from GitHub".
3. Repository: `FelixSchramm/credit-risk-modelling`. Branch: `main`. Main file
   path: `streamlit_app.py`.
4. Click "Advanced settings" and set **Python version 3.11**. Reason:
   `requirements.txt` pins `ortools<9.12` (via `optbinning`), which has no
   wheels for Python 3.13, the current default, so the install would fail.
   Leave secrets empty (the app needs none).
5. Choose a subdomain (the app URL, e.g. `credit-risk-<name>`), click
   "Deploy". The first start installs the pinned requirements and takes a few
   minutes.
6. When the app shows the start page, open the URL once in a private window
   (not logged in) to prove it is public. Click through a few pages and both
   languages.
7. Send the URL to the next session.

## After the app is live

- Replace the `APP_URL` comment under the README title with a visible link
  (badge or "Live demo" line).
- Set the URL as "Website" in the repo's About box (`gh repo edit --homepage <url>`).
- Open the hosted app and check all seven pages in both languages, light and
  dark and at a narrow width, including the first page load after sleep (cold
  start) and the SHAP explanation on the calculator.
- Close #38 and, with it, tick the epic #39.
