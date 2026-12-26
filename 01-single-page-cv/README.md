# Single-Page CV

Single-page HTML CV for Francisco Victorico Aguirre Jiménez, built for the
[roadmap.sh Frontend](https://roadmap.sh/frontend) project "Single-Page CV".

## What it includes

- Semantic HTML only — no CSS yet, styling comes in a later project:
  `header`, `main`, `section`, `article`, `address`, `time`, `footer`.
- SEO meta tags: `description`, `author`, `keywords`, `robots`.
- Open Graph tags for social sharing, including `og:type="profile"`.
- SVG favicon (`favicon.svg`) linked in the `head`.
- Sections: Skills, Education, Experience, Across the Internet.

## Run it

Open `index.html` in your browser, or serve the folder:

```powershell
npx.cmd serve .
```

## Before publishing

- [x] LinkedIn added under "Across the Internet":
  https://www.linkedin.com/in/vicwith-gg/ (the URL already published in the
  portfolio's structured data).
- [x] Exact UTVCO degrees added, as published in the portfolio: Ingeniería en
  Desarrollo y Gestión de Software Multiplataforma (2021–2023) and T.S.U. en
  Tecnologías de la Información (2019–2021).
- [ ] Add your phone number in the header only if you want it public (left out
  on purpose; the current number on file is +52 951 203 0791, while
  link.me/vicwithgg still shows the old one).
- [ ] Update `og:url` to the deployed URL of this page.
