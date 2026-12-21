# Student Calculator Suite

A free, browser-first calculator toolkit for students. All calculations run locally in your browser; no account or server upload is required.

## Available calculators

- [Scientific calculator](tools/scientific-calculator/)
- [Matrix calculator](tools/matrix-calculator/)
- [Equation solver](tools/equation-solver/)
- [Statistics calculator](tools/statistics-calculator/)
- [Number system converter](tools/number-system-converter/)
- [Unit converter](tools/unit-converter/)
- [Percentage calculator](tools/percentage-calculator/)
- [CGPA / GPA calculator](tools/cgpa-gpa-calculator/)
- [Physics calculator](tools/physics-calculator/)
- [Chemistry calculator](tools/chemistry-calculator/)

Browse the [complete calculator directory](tools/).

## Development

Open `index.html` in a modern browser or serve this folder with any static HTTP server.

## SEO pages

Each calculator has a static, crawlable landing page with a unique title, description, explanatory content, examples, FAQs and links to the interactive calculator. The production deployment is hosted at `https://www.docsansar.com/tools/student-calculator/`. Each SEO page uses an absolute canonical URL under `/tools/student-calculator/tools/`, and `sitemap.xml` lists the deployed app, directory and all calculator landing pages. Because this app is hosted below the domain root, the domain-level `robots.txt` must be managed by the Doc Sansar website rather than this repository.
