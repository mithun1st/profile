# Digital Business Card, Portfolio, and Resume

A static website with a digital business card homepage, portfolio, and resume, built with HTML, CSS, and JavaScript. Profile content is loaded from `data.json`; no build step or package installation is required.

## Live pages

Assuming GitHub Pages is enabled for this repository, the expected URLs are:

- Digital Business Card: [https://mithun1st.github.io/profile/](https://mithun1st.github.io/profile/)
- Portfolio: [https://mithun1st.github.io/profile/portfolio](https://mithun1st.github.io/profile/portfolio)
- Resume: [https://mithun1st.github.io/profile/resume](https://mithun1st.github.io/profile/resume)

## Run locally

Start a local server with `python3 -m http.server 8000`, then open [http://localhost:8000/](http://localhost:8000/), [http://localhost:8000/portfolio.html](http://localhost:8000/portfolio.html), or [http://localhost:8000/resume.html](http://localhost:8000/resume.html). Pages must be served over HTTP so they can fetch `data.json`.

## Update content

Edit `data.json` to update content:

- `personal_information`: name, photo, professional title, contact details, social links, and location
- `summary`: profile summary
- `projects`: project name, dates, role, optional URL, description, and image paths
- `work_experience`: company, job title, dates, and description
- `skills`: skill groups and their items
- `achievements`: name, associated information, result, and optional URL

## Files

- `index.html` — digital business card homepage
- `data.json` — profile and portfolio content
- `portfolio.html` — portfolio page, styles, and rendering logic
- `resume.html` — separate resume page
- `assets/` — profile photo and project images