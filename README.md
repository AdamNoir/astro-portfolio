
<p align="center">
  <img src=".github/banner.jpeg"  alt="Organization Logo" />
</p>

## Description

My personal portfolio: home page, projects and blog, with dark and light modes.

**Live demo:** https://ivangutierrez-dev.netlify.app

## Screenshots

| Dark | Light |
| :--: | :---: |
| ![Home, dark](/.github/screenshots/dark01.png) | ![Home, light](././.github/screenshots/white01.png) |
| ![Projects, dark](/.github/screenshots/dark02.png) | ![Projects, light](/.github/screenshots/white02.png) |

## Tech stack

- [Astro](https://astro.build) with Content Collections
- Plain CSS (no styling frameworks), using the [Inter](https://rsms.me/inter/) typeface
- [pnpm](https://pnpm.io/)

## Commands

All commands are run from the root of the project, from a terminal:

| Command        | Action                                       |
| :------------- | :------------------------------------------- |
| `pnpm install` | Installs dependencies                        |
| `pnpm dev`     | Starts local dev server at `localhost:4321`  |
| `pnpm build`   | Builds the production site to `./dist/`      |

## Project structure

```
src/
├── content/
│   ├── blog/              # one .md file per post
│   ├── projects.json      # cards on the Projects page
│   └── socialmedia.json   # icons on the home page
├── styles/global.css      # styles and themes (dark/light)
├── pages/                 # home, projects and blog
└── components/            # navbar, project card 
```

## Adding content

### A blog post

Create a `.md` file in `src/content/blog/` with this frontmatter:

```md
---
title: Post title
date: 2026-12-10
description: Short summary shown in the blog list.
---
```

### A project

Add an object to `src/content/projects.json`:

```json
{
  "id": "6",
  "name": "Project name",
  "description": "What it does.",
  "tags": ["AstroJS", "CSS"],
  "liveUrl": "",
  "sourceCodeUrl": "https://github.com/user/repo"
}
```

If `liveUrl` is empty, the "Live Preview" button is shown as disabled.

## Theming

The dark/light toggle is in the top bar, and the chosen theme is saved in `localStorage`. All colors are CSS variables defined at the top of `src/styles/global.css`.

## License

[MIT licensed](https://opensource.org/license/MIT).