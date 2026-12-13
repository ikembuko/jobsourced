JobSourced site package, built 2026-12-13

Upload every file in this folder to the root of the jobsourced.com hosting.

index.html       The job board (roles, role pages, About, FAQ).
r/<role>.html    A full page for each role and each merged listing, readable without scripts. Search engines and AI chatbots
                 index these. Share these addresses, for example https://jobsourced.com/r/m-swe.html.
og/<role>.png    The link preview picture for each role. og/default.png is the picture for the home page.
sitemap.xml      The list of every page, for search engines. robots.txt points to it.
feed.xml         The job feed for aggregators: one entry per role and country it is open to.
favicon.svg      The browser icon (favicon.ico and apple-touch-icon.png are copies for Safari and phones).

Settings are at the top of the script inside index.html: referral links, the sign-up address, operator and contact.
The sign-up form saves nothing until SIGNUP_ENDPOINT is set.
Click counts: add a Plausible or Google Analytics script to index.html and to the r/ pages.
Roles disappear 14 days after their last check, and openings counts after 10 days, so refresh the roles and rebuild.
