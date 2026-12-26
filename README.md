# Christos-Dionysios Gkanis — portfolio website

Plain HTML + CSS, no build step. Open `index.html` in a browser to preview.

## Files

```
index.html            Home: photo hero, image strip, interests, latest research, 3 featured projects
about.html            Background and goals
projects.html         All projects
projects/*.html       One page per project (links to the matching GitHub folder)
research.html         Conference presentation and papers in preparation
cv.html               HTML CV + PDF download button
contact.html          Email, GitHub, LinkedIn
css/style.css         All styling. Colours and fonts are at the top in :root
assets/img/           Figures (taken from the reports/presentation in the GitHub repo)
assets/cv/            Put Gkanis_CV.pdf here
assets/reports/       Downloadable project reports (PDF)
```

## Before publishing

Everything still to fill in is highlighted yellow on the page and marked `class="todo"`
or `<!-- EDIT: -->` in the HTML. Search for `todo` and `EDIT`. When you replace a
placeholder, also delete `class="todo"`.

1. Photo: save it as `assets/img/portrait.jpg` (portrait orientation, about 5:6) and in
   index.html and about.html change `portrait-placeholder.svg` to `portrait.jpg`.
2. LinkedIn URL (contact.html).
3. Robotic arm page: the key result number and a tool-path plot.
4. Blimp page: context, status, approach, results, prototype photos.
5. CV page: internship, IEEE RAS years/role, WRO 2019 vs 2018 entry, journal author list.
6. Export the corrected CV (no home address or phone) to `assets/cv/Gkanis_CV.pdf`.

## Adding a project

1. Copy a file in `projects/` and rename it.
2. Edit the title, summary, the four facts in the green header, the text and figures,
   and the GitHub link in the side box.
3. In `projects.html`, copy one `<a class="project">…</a>` block and update it.
4. Update the Previous/Next links and the "More projects" lists.

## Adding a project report

1. Save the finished, public-ready PDF in `assets/reports/` with a descriptive filename.
2. In the corresponding `projects/*.html` page, add the following link after the
   project summary and before the facts table, replacing the filename:

   ```html
   <a class="btn" href="../assets/reports/project-report.pdf" download>Download project report (PDF)</a>
   ```

3. Optionally add a `Project report` heading and download link in the sidebar, as
   in `projects/fea-library.html`. Include a short description of the report.
4. Only add the link when the PDF is available. Verify the file contains no private
   information that should not be published, then upload the page and PDF together.

## Publishing on GitHub Pages

1. Create a repository named `cdgkanis.github.io`.
2. Upload the contents of this folder (index.html at the top level).
3. Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. The site goes live at https://cdgkanis.github.io after a minute or two.
