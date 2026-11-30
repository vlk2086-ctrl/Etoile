# SCAD Industry Étoile website

A static website for SCAD Industry Étoile and its ten school Vanguards. Plain HTML and CSS, no build step.

## Pages

| File | Page |
| --- | --- |
| `index.html` | Home: hero, about, the ten Vanguards, quick facts, membership summary, FAQ, partners band |
| `vanguard-*.html` | One page per Vanguard (for example `vanguard-fashion.html`) |
| `membership.html` | Membership: the role, the commitment, the example post, the welcome kit |
| `partnerships.html` | SCAD Partnerships |
| `executives-in-residence.html` | Executives in Residence |
| `assets/` | All images |

Fonts (Fraunces and Inter) load from Google Fonts.

## Publish on GitHub Pages

1. Create a new repository on GitHub.
2. Upload the **contents** of this folder (the HTML files, `assets/`, and this README) to the root of the repository. Upload the files themselves, not the zip.
3. In the repository, go to **Settings > Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then **Save**.
5. After a minute or two, the site is live at `https://<your-username>.github.io/<repository-name>/`.

## Before the site goes public

- Replace `[CONTACT EMAIL]` (bottom section of every page) with the real address.
- Point the **Nominate a leader** and **Download the nomination form** buttons at the Qualtrics survey. Search the HTML files for `href="#contact"` to find them.
- A GitHub Pages site on a public repository can be seen by anyone. Confirm SCAD is comfortable publishing the partner names, the SCADpro photos, and the executive headshots, and that the site has the approvals SCAD's communications team requires.
- The welcome kit image and the example post are concept mockups.
