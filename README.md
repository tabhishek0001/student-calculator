# Student Calculator Suite

A free, browser-first calculator toolkit for students. All calculations run locally in your browser; no account or server upload is required.

## Available calculators

- [Scientific calculator](scientific-calculator/)
- [Matrix calculator](matrix-calculator/)
- [Equation solver](equation-solver/)
- [Statistics calculator](statistics-calculator/)
- [Number system converter](number-system-converter/)
- [Unit converter](unit-converter/)
- [Percentage calculator](percentage-calculator/)
- [CGPA / GPA calculator](cgpa-gpa-calculator/)
- [Physics calculator](physics-calculator/)
- [Chemistry calculator](chemistry-calculator/)

Browse the [complete calculator directory](calculators/).

## Development

Open `index.html` in a modern browser or serve this folder with any static HTTP server.

## SEO pages

Each calculator has a static, crawlable landing page with a unique title, description, explanatory content, examples, FAQs and links to the interactive calculator. The production deployment is hosted at `https://www.docsansar.com/tools/student-calculator/`. Each calculator landing page lives at the repository root in its own directory and uses an absolute canonical URL under `/tools/student-calculator/<calculator-slug>/`. The `calculators/` directory provides the directory page, and `sitemap.xml` lists the deployed app, directory and all calculator landing pages. Because this app is hosted below the domain root, the domain-level `robots.txt` must be managed by the Doc Sansar website rather than this repository.
