# Cognition, Motion & Neuroscience Lab website

The website of the Cognition, Motion & Neuroscience Lab (Prof. Dr. Cristina Becchio, [University Medical Center Hamburg-Eppendorf](https://uke.de)): <https://cmon-uke.github.io/website/>

Questions, an invitation to the website editor, or something looks broken: ask Peter.

## Quick guide

Most changes are made in the **website editor** at <https://app.pagescms.org>. You don't need a GitHub account: Peter sends you an invitation by e-mail, and you sign in with that address. Open **cmon-uke/website**; the menu on the left lists everything you can edit. Click **Save** when you're done. The change is live about two minutes later (reload the page if you still see the old version).

### Update my profile, photo, or links

1. Open **Team profiles** and click your name.
2. Change the fields you want: role, short bio, interests, education, biography.
3. **Links:** add one line per link. Copy the icon names from an existing profile: `envelope` (e-mail), `graduation-cap` (Google Scholar), and `globe` (website) use icon pack `fas`; `orcid` uses `fab`.
4. **Photo:** open **Media → Team photos**, go into your folder, and upload a square photo named `avatar.jpg`, at least 600 × 600 px with your face in the center. It replaces the old one.

### Add a publication

1. Copy the paper's BibTeX entry, e.g. from Google Scholar (*Cite → BibTeX*).
2. Open **Publications (BibTeX)** and paste the entry at the top, below the comment lines that start with `%`.
3. Check two things before saving:
   - Replace curly brackets `{ }` inside titles or author names with nothing or with quotation marks. Only the outer brackets of the entry stay.
   - The name right after `@article{` (the key) must not be used by another entry. A good pattern is first author, year, first word of the title: `pansardi2026altruistic`.
4. Save, wait two minutes, and check that the publications page still shows the full list.

### Change the selected publications

The five papers at the top of the publications page are chosen by their keys.

1. Open **Publications page (selected publications, author filter)**.
2. Find `bibtexkey="^(...)$"` and replace a key between the `|` signs with the key of the paper you want. Look keys up in **Publications (BibTeX)**.

### Add or change a lab meeting

Lab meetings are not edited in the website editor but in the Google Sheet **Lab Meeting Schedule** (lab Google Drive), tab **Public**. Every row of that tab appears on the Events page.

- Write dates as `DD.MM.YYYY` and times as `11:30`.
- Meetings whose date has passed disappear from the website by themselves. You can move old rows to the **History** tab whenever you like.
- If **Location** or **Description** contains the word *private* or *internal*, the website shows "Internal lab meeting" instead of the name. The name stays visible in the sheet.
- The **Description** text appears when someone clicks the event.

### Announce a study that is recruiting

1. Open **Current experiments**.
2. Replace the sentence under `text: |` with one line per study (keep the indentation):

   ```text
   {{% cta cta_link="https://link-to-the-study-advert" cta_text="Study title" %}}
   ```

3. When no study is recruiting, put the sentence "We are not currently recruiting …" back.

### Add a project, or move one to past projects

- **New project:** open **Projects** and add a new entry with a title and text. Ask Peter to add the picture (`featured.jpg`).
- **Current or past:** in the project, switch **Current project** on or off. Current projects appear on the home page under "Current projects", the others under "Past projects".

### A new lab member, or someone leaves

- **New member:** open **Team profiles** and add a new entry. Enter the display name (e.g. "Valeria Peviani") and, as **Username**, the same name in lowercase with hyphens (`valeria-peviani`). Choose the group **Lab members**. Then ask Peter to add the name to the author filter of the publications page.
- **Someone leaves:** in their profile, set **Groups on the team page** to `Alumni` and the role to e.g. `Former Postdoc`.

## Rules that break the site if ignored

- **Publications:** no curly brackets inside titles or author names, and no `@` sign in the comment lines at the top. Either makes the list disappear.
- **Team groups** must be spelled exactly: `Principal Investigator`, `Lab members`, `Affiliated`, `Alumni`.
- **Meeting dates** must be `DD.MM.YYYY`; otherwise the date is not shown and old meetings are not hidden.

If the site looks broken after a change, tell Peter. Nothing is lost: every change is stored, and the previous version can be restored.

## For maintainers

### How the site is built

The site is built with [Hugo](https://gohugo.io) and the [Hugo Blox research group theme](https://github.com/HugoBlox/hugo-blox-builder). Every change to the `main` branch is published automatically: a GitHub Action ([.github/workflows/hugo.yml](.github/workflows/hugo.yml)) builds the site and deploys it to GitHub Pages, about two minutes later. You can follow each build on the repository's **Actions** tab. A red cross means the build failed and the live site still shows the previous version.

Other ways to make a change:

- **GitHub in the browser:** open the file on github.com, click the pencil icon, edit, then click *Commit changes*. You need write access to the repository.
- **Locally (for layout changes):** clone the repository, install Hugo (extended edition, version 0.128.0 as in the workflow) and Go, and run `hugo server`. Then open the address it prints (usually <http://localhost:1313>) to check your change before you push it.

### What lives where

| Content | File | Notes |
|---|---|---|
| Team profile | `content/authors/<folder>/_index.md` and `avatar.jpg` | One folder per person. The `authors:` field must equal the folder name. Some older profiles use Windows line endings (CRLF); keep them. |
| Publications | `content/publications/bibliography.bib` | Read by `content/publications/bibtex_js.js` with a regular expression: an `@` anywhere, also in a `%` comment, starts an entry. |
| Publications page | `content/publications/_index.md` | Selected publications (`bibtexkey`); names for "Filter by Author" (`authorsList`, spelled as in the BibTeX author field, e.g. `"P. Bouss"`); the full list shows years from `generateBibliographyHTML(2002, …)` on, so lower that number if an older paper is added. |
| Current experiments | `content/current.md` | |
| Events (lab meetings) | Google Sheet "Lab Meeting Schedule", tab `Public` (published to the web as CSV) | Not in this repository. The code, including the filters for past dates and private meetings, is in `content/event/_index.md`. |
| Projects | `content/project/<name>/index.md` and `featured.jpg` | `featured: true` marks a current project. |
| Home, research, contact | `content/_index.md`, `content/research.md`, `content/contact/index.md` | Built from blocks. Keep the indentation. |
| Menu, site settings | `config/_default/menus.yaml`, `config/_default/params.yaml` | Change rarely. |
| Images used in pages | `assets/media/` | |

### If a build fails

Open the failed run on the **Actions** tab. The error usually names the file. The most common causes are wrong indentation or a missing `---` in the header of a Markdown file, and curly brackets or special characters in YAML values (put such values in quotes). To go back, revert the last commit on GitHub.

### Website editor (Pages CMS)

- The editor reads its forms from [.pages.yml](.pages.yml). A new field in profiles or projects has to be added there before editors can see it.
- Invite editors in the editor under **Settings → Collaborators**. The Pages CMS app is installed on the cmon-uke GitHub account.
- New profile folders are named after the display name in lowercase with hyphens; photos go through the **Team photos** media library.
- Saving through the editor rewrites the header of the file and removes the template's explanatory comments. This doesn't affect the site.

### Other notes

- Building locally changes `assets/jsconfig.json`; don't commit that change.
- The People page uses a copy of the theme's people block ([layouts/partials/blocks/people.html](layouts/partials/blocks/people.html), from blox-bootstrap v5.9.7). The only change: each card gets a class per group (`people-group-lab-members`, `people-group-alumni`, …), which [assets/scss/custom.scss](assets/scss/custom.scss) uses for card widths and photo sizes. After a theme update, compare the copy with the theme's version.
- The theme still includes the Decap CMS and Netlify plugins from the template (`config/_default/module.yaml`). Neither is used on GitHub Pages.
- Until December 2026 the publication list lived in the Google Doc "Lab Publication List" in the lab Drive; the site no longer reads it.
