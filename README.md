# Dr. Hoda El Kolaly - AUC digital business card

Static site (HTML, CSS, vanilla JS). Works on GitHub Pages, no build step.

## Publish
1. Create a public repo named `hoda-card`.
2. Upload the CONTENTS of this folder to the repo root.
3. Settings > Pages > Deploy from a branch > main > / (root) > Save.
4. Live at https://ahsalama74.github.io/hoda-card/

## Edit details
- `config.js`: name, title, phone, email, website, LinkedIn. Leave "" to hide.
- `hoda-el-kolaly.vcf`: the contact file phones save. Keep in step with config.js.
- `index.html`: <title> and og:/twitter: tags (link previews).
- To add a photo: save it as assets/hoda-el-kolaly.jpg (480 px square) and add an <img id="avatar-img"> inside the avatar block.
