# Nathish Krishna Gunasekaran · Portfolio

My personal portfolio, shown as an interactive 3D computer chip. Each block on the chip is a section of my work, and a small guide rover flies to whichever block you click. **Start the tour** visits every block one by one. A plain **Quick overview** below the chip lists everything for fast reading.

Live site: https://nathish2007-crypto.github.io/Portfolio/

## Sections

About · Projects · Skills · Hackathons · Patent · Certifications · Contact

## Built with

Plain HTML, CSS and JavaScript in a single `index.html`. No frameworks and no build step. The chip and rover are hand-drawn isometric SVG, and the rover's flight, the camera zoom and the tour run in vanilla JavaScript.

## Editing

All the text lives in `index.html`:

- the section content is in the JSON block near the end of the file (`<script type="application/json" id="data">`)
- the same content appears again in the Quick overview section, so update both places
- replace `resume.pdf` to update the resume download
