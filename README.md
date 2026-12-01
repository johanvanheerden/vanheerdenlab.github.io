# van Heerden Lab website

Static website for the van Heerden Lab (Vrije Universiteit Amsterdam), served with GitHub Pages at vanheerdenlab.com.

## Structure

| File | Page |
| --- | --- |
| `index.html` | Home: about the group and research interests |
| `team.html` | Team and collaborators |
| `publications.html` | Selected publications |
| `resources.html` | Biosensors, software and protocols |
| `join.html` | Positions and student projects |
| `assets/css/style.css` | All styling (colours are set at the top of the file) |
| `assets/img/` | Images: hero graphic, favicon, team photos |

Every page repeats the same header and footer. If you change the navigation or the footer, change it in all five pages.

## Editing

- **Text:** open the HTML file on GitHub, click the pencil icon, edit the text between the tags, and commit. The site updates within a minute or two.
- **New team member:** in `team.html`, copy an existing `<div class="person">…</div>` block and change the name, role and description.
- **Photos:** upload a square image to `assets/img/people/`, then replace the `<div class="avatar">…</div>` with `<img class="avatar" src="assets/img/people/filename.jpg" alt="Name">`.
- **Publications:** copy an existing `<li>…</li>` in `publications.html`. Put your own name inside `<span class="me">…</span>` to highlight it.

## Do not delete

The `CNAME` file in this repository holds the custom domain. GitHub created it when the domain was set up; keep it when uploading or replacing files.
