OMGKHUB WEBSITE - README
==========================

FOLDER STRUCTURE
-----------------
index.html       Home
about.html       About (company profile, team, executive summary)
services.html    Full service index (11 lines)
process.html     Delivery workflow
why-us.html      Why choose OMGKHUB
work.html        Past work / portfolio
contact.html     Contact page, general message form, and service booking form
404.html         Custom not-found page
robots.txt       Search engine crawl rules
sitemap.xml      Search engine sitemap
css/style.css    All styling, shared across every page
js/main.js       All interactivity, shared across every page (loaded in the browser)
js/build_partials.js   Shared head, header, footer, and modal templates (Node.js)
js/generate.js   The generator: builds every HTML page from the partials above
images/          Logo, photos, and where new "Past Work" images go

Keep this folder structure intact when you upload it anywhere (Netlify,
GitHub Pages, cPanel, etc.). The pages reference css/style.css, js/main.js,
and images/ using relative paths, so the folders must stay next to the
HTML files.

HOW THE SITE IS BUILT
-----------------------
This site is generated, not hand-written page by page. js/build_partials.js
holds the shared head, nav, footer, and popup-form markup. js/generate.js
holds each page's actual content and writes out every .html file.

To make a change that should apply everywhere (contact details, social
links, nav links, footer, or the popup forms), edit js/build_partials.js.
To change content specific to one page (services, stats, team bios, etc.),
edit the matching function in js/generate.js.

After editing either file, regenerate every page by running, from the
repo root, with Node.js installed:

    node js/generate.js

This overwrites index.html, about.html, services.html, process.html,
why-us.html, work.html, contact.html, and 404.html with fresh output.
Do not hand-edit those HTML files directly unless you are making a
one-off fix, since the next run of generate.js will overwrite them.

CONTACT FORMS: NETLIFY FORMS
-------------------------------
Every form on this site uses Netlify Forms (data-netlify="true"), Netlify's
built-in form handling. Like all Netlify Forms, they only work once this
site is actually deployed on Netlify; they will not submit anywhere if a
page is just opened locally or hosted elsewhere.

There are five distinct forms on the site, each with its own name so
Netlify tracks them separately:

  1. "contact"              Main message form on contact.html
  2. "service-booking"      Second form on contact.html, for ordering
                             a specific service
  3. "service-request"      Inline quote-request form on services.html
  4. "callback"             "Request a Callback" popup, available site-wide
  5. "service-request-modal"  "Service Request" popup, available site-wide

Each already includes the hidden form-name field Netlify needs to match
a submission to the right form, plus Netlify's own honeypot spam field
(netlify-honeypot="bot-field").

WHERE SUBMISSIONS GO
-----------------------
Once deployed, all five forms' submissions appear under:
  Netlify dashboard > Site settings > Forms

Netlify does not email submissions anywhere by default. To have them
forwarded automatically, go to Site settings > Forms > Form notifications >
Add notification > Email notification, and set the destination to
omgkhubng@gmail.com (or whichever inbox you prefer). Repeat this for each
of the five forms if you want all of them to notify by email.

ADDING YOUR OWN PHOTOS
-------------------------
images/image1.jpeg, image2.jpeg, and image3.jpeg are already in use across
the site (hero photo, work samples, etc.). To swap any of them, replace
the file in place with a new image using the same filename, or edit the
relevant <img src="images/..."> reference in js/generate.js and regenerate.

SOCIAL LINKS
-------------
Live: TikTok, X, YouTube, Snapchat.
Pending (dimmed, disabled): LinkedIn, Telegram.
To activate a pending one, open js/build_partials.js, find the matching
<a class="social-icon pending" href="#" ...> line in footerPartial(),
replace href="#" with the real profile URL, remove the "pending" class,
then run node js/generate.js to rebuild every page.

CONTACT DETAILS ON FILE
--------------------------
Phone:    +234 805 777 7884
Email:    omgkhubng@gmail.com
Location: Moniya, Ibadan, Nigeria
