# EconoLearn

A free, responsive Economics learning website built with HTML, CSS and vanilla JavaScript. It requires no API key, database, login or paid library.

## Features

- Responsive homepage and navigation
- Seven working calculators: GDP expenditure, inflation, midpoint price elasticity, real GDP growth, compound interest, percentage change and arithmetic mean
- Six subject study guides with original introductory notes
- Searchable A–Z glossary (40 terms)
- 20 original multiple-choice practice questions with feedback, score and answer review
- Graph Lab: demand/supply, cost curves, PPF and Phillips curve (schematic, adjustable graphs)
- About, Contact, Sources, Privacy and Terms pages

## Run locally on Windows

1. Extract the ZIP file.
2. Open the `EconoLearn` folder.
3. Double-click `index.html` to view the site.

For the most reliable local testing, use Python's built-in static server:

1. Open the project folder in File Explorer.
2. Click the address bar, type `cmd`, and press Enter.
3. Run:

   ```bat
   python -m http.server 8000
   ```

4. Open `http://localhost:8000` in your browser.
5. Stop the server with `Ctrl+C`.

Python is only used to serve files locally; the website itself runs in the browser.

## GitHub Pages deployment

1. Create a GitHub repository, for example `econolearn`.
2. Upload the contents of this project folder (make sure `index.html` is at the repository root).
3. In GitHub, open **Settings → Pages**.
4. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for the Pages deployment and open the URL shown by GitHub.

The project uses relative paths, so it can be hosted in a repository subpath.

## Project structure

```text
EconoLearn/
├── index.html
├── calculators.html
├── about.html
├── contact.html
├── sources.html
├── privacy.html
├── terms.html
├── calculators/
│   ├── gdp.html
│   ├── inflation.html
│   ├── elasticity.html
│   ├── growth.html
│   ├── interest.html
│   ├── percentage.html
│   └── mean.html
├── learning/
│   ├── index.html
│   └── [six subject pages]
├── practice/index.html
├── dictionary/index.html
├── graphs/index.html
├── css/styles.css
└── js/app.js
```

## Maintenance

- Update navigation and footer links in `js/app.js`.
- Add calculator logic in `runCalc()` and calculator fields in `calculatorMarkup()`.
- Add or edit subject notes in `subjectDetails`.
- Add glossary terms to `glossary`.
- Add quiz questions to `questions`; keep four options and an exact matching correct-answer string.
- Graph drawing is in `initGraphs()`.
- Update the privacy page if you add analytics, cookies, accounts or external services.

## Testing checklist

- [ ] Homepage calculator and subject cards navigate correctly
- [ ] All header/footer links open the intended page
- [ ] Mobile menu opens and closes and updates `aria-expanded`
- [ ] GDP calculator: 500, 120, 200, 90, 70 → 840
- [ ] Inflation: 120 → 126 → 5%
- [ ] Elasticity: P 10→12 and Q 100→80 → about -1.22
- [ ] Growth: 2000→2080 → 4%
- [ ] Compound interest: 1000, 5%, monthly, 2 years → about 1105.16
- [ ] Percentage: 80→100 → 25%
- [ ] Mean: 4, 7, 10 → 7
- [ ] Invalid values and zero denominators show clear errors
- [ ] Dictionary search and A–Z filter work
- [ ] Quiz topic selection, feedback, score, review and retry work
- [ ] Graph selection and slider update the graph
- [ ] Test at desktop, tablet and mobile widths

## Notes

- Graphs are illustrative models, not empirical datasets.
- Quiz and calculator state is not stored or sent to a server.
- The site uses Google Fonts by default; remove the `@import` in `css/styles.css` for a fully system-font version.
- Future AI features should use a secure backend. Never place secret API keys in frontend JavaScript.
