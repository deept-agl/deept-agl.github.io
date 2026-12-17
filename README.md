# Deepti Agrawal: Data Engineer portfolio website (React + GitHub Pages)

**My personal portfolio: Snowflake data engineering and Gen AI projects, work experience, education and contact, built with React and hosted free on GitHub Pages.**

🔗 **Live site:** [deept-agl.github.io](https://deept-agl.github.io/#/home)

---

## What's on the site

- **Home:** who I am and what I build
- **Experience:** data engineering roles
- **Projects:** project cards linking to the GitHub repos
- **Education**
- **Contact and resume**

All content (text, links, project list) lives in one file, [`src/portfolio.js`](src/portfolio.js), so updating the site rarely needs a code change.

## Architecture

```mermaid
flowchart TB
    P["src/portfolio.js<br/>all content + links"] --> APP["React app<br/>pages · containers · components"]
    T["src/theme.js<br/>colours"] --> APP
    APP -->|npm run build| B["build/"]
    B -->|npm run deploy<br/>gh-pages| GP["gh-pages branch"] --> SITE["deept-agl.github.io"]
```

## Prerequisites

- Node.js 16 LTS (the project uses `react-scripts` and `node-sass`, which don't build on the newest Node versions)
- npm

## Run it locally

```bash
git clone https://github.com/deept-agl/deept-agl.github.io.git
cd deept-agl.github.io
npm install
npm start          # opens http://localhost:3000
```

## Make it your own

1. Edit `src/portfolio.js`: name, greeting, social links, experience, projects, education.
2. Change colours in `src/theme.js`.
3. Replace images in `src/assets/images/` and `public/`.
4. Set `"homepage"` in `package.json` to `https://<your-username>.github.io`.

## Deploy

```bash
npm run deploy     # builds, then pushes build/ to the gh-pages branch
```

In the repo settings, under Pages, set the source to the `gh-pages` branch.

## Troubleshooting

| Problem | Fix |
|---|---|
| `node-sass` fails to install | Use Node 16 (`nvm use 16`), or replace `node-sass` with `sass`. |
| `error:0308010C:digital envelope routines::unsupported` | You're on Node 17+. Use Node 16, or run with `NODE_OPTIONS=--openssl-legacy-provider`. |
| Blank page after deploy | Check `homepage` in `package.json` and that Pages serves the `gh-pages` branch. |

## Credits

Based on the open-source portfolio template by [tejaswinidhupad](https://github.com/tejaswinidhupad/tejaswinidhupad.github.io).
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
