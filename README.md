# Cognition, Motion & Neuroscience Lab website

Source of the website of the Cognition, Motion & Neuroscience Lab (Prof. Dr. Cristina Becchio, [University Medical Center Hamburg-Eppendorf](https://uke.de)): <https://cmon-uke.github.io/website/>

The site is built with [Hugo](https://gohugo.io) and the [Hugo Blox research group theme](https://github.com/HugoBlox/hugo-blox-builder). Every change to the `main` branch is published automatically. A GitHub Action ([.github/workflows/hugo.yml](.github/workflows/hugo.yml)) builds the site and deploys it to GitHub Pages, and the change is live about two minutes later. You can follow each build on the repository's **Actions** tab. A red cross means the build failed and the live site still shows the previous version.

## Three ways to make a change

1. **Website editor (no GitHub account needed).** Go to <https://app.pagescms.org> and sign in with the e-mail address your invitation was sent to. You'll see forms for team profiles and projects, and a text editor for the other pages. Click *Save* and the change goes live. Ask the website maintainer for an invitation.
2. **GitHub in the browser.** Open the file on github.com, click the pencil icon, edit, then click *Commit changes*. You need write access to the repository.
3. **Locally (for layout changes).** Clone the repository, install Hugo (extended edition) and Go, and run `hugo server`. Then open the address it prints (usually <http://localhost:1313>) to check your change before you push it.

## What lives where

| Content | File | Notes |
|---|---|---|
| Team profile | `content/authors/<folder>/_index.md` and `avatar.jpg` | One folder per person (e.g. `VPeviani`). The `authors:` field must equal the folder name. |
| Team page groups | `user_groups:` in each profile | The team page shows these groups: `Principal Investigator`, `Lab members`, `Affiliated`, `Alumni`. Spelling and capitals must match exactly. To move someone to alumni, change their group to `Alumni` and their role to e.g. `Former Postdoc`. |
| Publications | [content/publications/bibliography.bib](content/publications/bibliography.bib) | BibTeX; see below. |
| Current experiments | `content/current.md` | Instructions are inside the file. |
| Events (lab meetings) | Google Sheet "Lab Meeting Schedule", tab `Public` | Not in this repository. Rows in the `Public` tab appear on the Events page; the Description column shows when an event is clicked. Rows dated before today are hidden automatically (dates as DD.MM.YYYY); moving them to the `History` tab is optional tidying. If Location or Description contains "private" or "internal", the page shows "Internal lab meeting" instead of the name in Who. The code is in `content/event/_index.md`; leave it alone unless you know JavaScript. |
| Projects | `content/project/<name>/index.md` and `featured.jpg` | |
| Home, research, contact | `content/_index.md`, `content/research.md`, `content/contact/index.md` | Built from blocks. Keep the indentation. |
| Menu, site settings | `config/_default/menus.yaml`, `config/_default/params.yaml` | Change rarely. |
| Images used in pages | `assets/media/` | |

### Profiles

Fill in the fields at the top of `_index.md` (the part between the two `---` lines), and put your biography in Markdown below it. Your photo is `avatar.jpg` in the same folder; a square image works best. Icons for links (e-mail, ORCID, Google Scholar, ...) come from [Font Awesome](https://fontawesome.com/v5/search). Copy the pattern from an existing profile: `envelope`, `graduation-cap`, and `globe` use pack `fas`; `orcid` and `researchgate` use pack `fab`.

In the website editor, upload your photo under *Media → Team photos* into your own folder, named `avatar.jpg`.

For a **new profile** in the website editor, the folder is named after the display name in lowercase with hyphens ("Valeria Peviani" becomes `valeria-peviani`). Enter that same value as *Username*.

### Publications

The publications page ([content/publications/_index.md](content/publications/_index.md)) reads [content/publications/bibliography.bib](content/publications/bibliography.bib). To add a paper, add its BibTeX entry at the top of that file (in Pages CMS under "Publications (BibTeX)", or on GitHub with the pencil icon). Use quotation marks around values: curly brackets inside titles or author lists, common in Google Scholar exports, break the list. Until December 2026 the list lived in the Google Doc "Lab Publication List" in the lab Drive; that Doc is no longer read by the site.

The "Selected publications" at the top of the page are chosen by BibTeX key in the `bibtexkey` attribute in `_index.md`. The full list only shows years from `generateBibliographyHTML(2002, …)` onward (bottom of `_index.md`); lower that number if an older paper is added.

### New lab members and the publication filter

The "Filter by Author" menu on the publications page only lists names in `authorsList` at the top of `content/publications/_index.md`. When someone joins, add their name there exactly as it appears in the BibTeX author field (e.g. `"P. Bouss"`); a name only shows up once they have a publication in the list.

### Current experiments

Replace the `text:` field in `content/current.md` with one button per study:

```
{{% cta cta_link="https://link-to-the-study-advert" cta_text="Study title" %}}
```

When no study is recruiting, put the placeholder sentence back.

## If a build fails

Open the failed run on the **Actions** tab. The error usually names the file. The most common causes are wrong indentation or a missing `---` in the header of a Markdown file, and curly brackets or special characters in YAML values (put such values in quotes). To go back, revert the last commit on GitHub, or undo the change in the website editor.

## Maintenance notes

- The website editor reads its forms from [.pages.yml](.pages.yml). A new field in profiles or projects has to be added there before editors can see it.
- Saving through the website editor rewrites the header of the file and removes the template's explanatory comments. This doesn't affect the site.
- The theme still includes the Decap CMS and Netlify plugins from the template (`config/_default/module.yaml`). Neither is used on GitHub Pages.
