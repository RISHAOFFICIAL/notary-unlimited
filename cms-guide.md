# Notary Unlimited site admin guide

Plain English setup for Ericka and Risha. No coding needed to change a price.

## What this is

The website at notaryunlimitedmi.com now has a small dashboard at notaryunlimitedmi.com/admin/.

Ericka can change her phone number, email, service prices, travel fees, after hours fees, and other prices there. When she presses Save, the live site updates in about 1 minute.

The prices live in one file, content.json, at the top of the website repo. The home page reads that file every time it loads, so the service cards, the travel fee list, and the FAQ answer always show the same prices.

## What Ericka needs first

1. A GitHub account. If she does not have one, she can make a free one at github.com/signup. Any email works.
2. An access token from Risha. See the next section. Ericka pastes it once in the dashboard and it stays saved in her own browser.

## How Risha creates the token

Do this once. The token belongs to Risha's GitHub account and only works for this one website repo.

1. Sign in to GitHub as RISHAOFFICIAL.
2. Go to Settings, then Developer settings, then Personal access tokens, then Fine-grained tokens.
3. Press Generate new token.
4. Name it "Notary Unlimited admin".
5. Set it to expire in 90 days, or 1 year if you want fewer renewals.
6. Under Repository access, choose Only select repositories, then pick RISHAOFFICIAL/notary-unlimited.
7. Under Permissions, open Repository permissions, set Contents to Read and write. Leave everything else at No access.
8. Press Generate token and copy the token right away. GitHub only shows it once.
9. Give the token to Ericka in person or by a private message she can copy from. Never post it in a public place.

If the token is ever shared by mistake, delete it in the same GitHub screen and make a new one.

## How Ericka uses the dashboard

1. Open notaryunlimitedmi.com/admin/ on her phone or computer.
2. Paste the token in Step 1 and press "Save token in this browser". She only does this once per device or browser.
3. Change any price or contact detail in Step 2. Prices should include the dollar sign, for example $25.
4. Press "Save changes to the live site" in Step 3.
5. Wait about 1 minute, then refresh notaryunlimitedmi.com and check the new price shows.

## If Ericka has no token

She can still use the dashboard. Change the prices, then press "Download JSON instead" and email the downloaded content.json file to Risha. Risha puts that file in the repo and the site updates.

## If a save fails

- "Could not read the current file" or a 401 or 403 message usually means the token expired or was typed wrong. Risha can make a fresh token using the steps above.
- If the site does not update after a few minutes, refresh the page. GitHub Pages can take a minute to publish.
- The old prices stay on the page if the price file cannot load, so the site never goes blank.

## For Risha or a developer

- Repo: RISHAOFFICIAL/notary-unlimited, branch master, GitHub Pages, domain notaryunlimitedmi.com.
- content.json is the single source of truth. index.html loads it on page load and applies it to the service price lines, travel fees, after hours amounts, additional service amounts, and the FAQ cost answer. The text already in index.html is the fallback if the file cannot load.
- admin/index.html saves by calling the GitHub REST API: GET then PUT /repos/RISHAOFFICIAL/notary-unlimited/contents/content.json on branch master. The token lives only in the browser localStorage key nu_admin_token. No token, password, or secret is stored in the repo.
- The admin page has a noindex meta tag so search engines do not list it.
