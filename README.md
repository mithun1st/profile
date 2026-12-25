# Portfolio And Resume

A static website with a landing page, portfolio, resume, and digital visiting card, built with HTML, CSS, and JavaScript. Profile content is loaded from `data.json`; no build step or package installation is required.

## Live pages

Assuming GitHub Pages is enabled for this repository, the expected URLs are:

- Home: [https://mithun1st.github.io/profile/](https://mithun1st.github.io/profile/)
- Portfolio: [https://mithun1st.github.io/profile/portfolio](https://mithun1st.github.io/profile/portfolio)
- Resume: [https://mithun1st.github.io/profile/resume](https://mithun1st.github.io/profile/resume)
- Digital visiting card: [https://mithun1st.github.io/profile/card.html](https://mithun1st.github.io/profile/card.html)

## Run locally

From the project directory, start a local web server:

```sh
python3 -m http.server 8000
```

Open [http://localhost:8000/](http://localhost:8000/), [http://localhost:8000/portfolio.html](http://localhost:8000/portfolio.html), [http://localhost:8000/resume.html](http://localhost:8000/resume.html), or [http://localhost:8000/card.html](http://localhost:8000/card.html). Pages must be served over HTTP so they can fetch `data.json`.

## Update content

Edit `data.json` to update content:

- `personal_information`: name, photo, professional title, contact details, social links, and location
- `summary`: profile summary
- `projects`: project name, dates, role, optional URL, description, and image paths
- `work_experience`: company, job title, dates, and description
- `skills`: skill groups and their items
- `achievements`: name, associated information, result, and optional URL

## Files

- `index.html` — landing page linking to the portfolio, resume, and digital card
- `data.json` — portfolio content
- `portfolio.html` — portfolio page, styles, and rendering logic
- `resume.html` — separate resume page
- `card.html` — printable visiting card with a portfolio QR code and vCard download
- `assets/` — profile photo and project images
