# Last Rodeo Insurance, LLC, Prescott area

Website for Last Rodeo Insurance, LLC (GEICO local agent) serving the Prescott area: Prescott, Prescott Valley, Chino Valley, Paulden, Dewey-Humboldt, Mayer and Cordes Lakes, Skull Valley, Williamson Valley.

- `index.html` is the homepage. Edit the `CONFIG` block near the bottom to change phone, email, address, hours, license numbers or the form endpoint.
- `auto-insurance.html`, `mobile-home-insurance.html`, `rv-insurance.html`, `motorcycle-insurance.html` and `side-by-side-insurance.html` are the coverage pages.
- `insurance-<town>-az.html` is one page per town. Sedona, Williams and Kingman live on flagstaffhomeinsurance.com; their files here only forward visitors. Cottonwood and Camp Verde live here, and the Flagstaff site forwards to them.
- Served with GitHub Pages (Settings > Pages > Deploy from a branch > main > /(root)).

Custom domain: https://prescottinsuranceagent.com/ (set in the `CNAME` file). If it ever changes, replace it in every file (canonical links, structured data, sitemap.xml and robots.txt), then resubmit the sitemap in Google Search Console and Bing Webmaster Tools.
- The long-named `.txt` file proves site ownership to IndexNow, which tells Bing about page changes. Leave it in place.
