---
layout: default
title: How I Built My E-Portfolio
---

# How I Built My GitHub Pages E-Portfolio

## Introduction

This guide explains how I created my personal e-portfolio with GitHub Pages and the Minimal Jekyll theme. It covers repository setup, theme installation, portfolio customization, subpage creation, and publication.

## Milestone I: Creating the Portfolio

### 1. Create a GitHub Pages repository

I created a repository named `marcorocha-nam.github.io`, because GitHub Pages uses `<github-username>.github.io` as the URL for a personal site. The published portfolio is available at [marcorocha-nam.github.io](https://marcorocha-nam.github.io/).

See the official [GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site).

### 2. Clone the repository to my computer

I opened the repository on GitHub, selected **Code**, and copied the HTTPS URL. In Visual Studio Code, I used **Git: Clone**, selected a local folder, and opened the cloned repository.

The [Visual Studio Code GitHub documentation](https://code.visualstudio.com/docs/sourcecontrol/overview) explains cloning and source-control workflows.

### 3. Download the Minimal theme

I opened the [Minimal theme source repository](https://github.com/pages-themes/minimal) and downloaded the project as a ZIP file rather than forking it. I could not fork the theme directly because the repository name `<github-username>.github.io` is already required for my personal Pages site.

The [Minimal theme demo](https://pages-themes.github.io/minimal/) shows the theme before customization.

![The standard Minimal theme demo](../assets/img/screenshots/minimal-theme-demo.png)

### 4. Add the theme files to my repository

I unzipped the theme and copied its contents into the local `marcorocha-nam.github.io` repository. This included the `_layouts`, `_sass`, and `assets` folders, along with `_config.yml` and `index.md`.

### 5. Configure the theme and portfolio details

I configured `_config.yml` to use `jekyll-theme-minimal`. I set the site title, description, headshot file, and download-button preference. I replaced `assets/img/logo.png` with my headshot while retaining the original file name.

The theme's [README and configuration variables](https://github.com/pages-themes/minimal#usage) explain which settings Jekyll reads when building the site.

### 6. Write my portfolio homepage

I replaced the root `index.md` sample content with my professional summary, work experience, education, projects, skills, languages, and contact information. I used Markdown headings, italics, bold text, lists, links, and inline code.

The [Markdown guide](https://www.markdownguide.org/basic-syntax/) was useful for reviewing headings, emphasis, lists, and links.

### 7. Commit & publish

After making the changes, I committed and pushed them to the `main` branch. I checked the repository's **Actions** tab for a successful **pages build and deployment** run, then visited [my published portfolio](https://marcorocha-nam.github.io/) to confirm the updates were live.

![My published GitHub Pages portfolio](../assets/img/screenshots/portfolio-milestone-i.png)

## Milestone II: Creating This Subpage

### 1. Create the subpage Markdown file

I created a folder named `how-i-built-my-e-portfolio` and added an `index.md` file inside it. Jekyll uses this folder-and-file structure to publish the subpage at [marcorocha-nam.github.io/how-i-built-my-e-portfolio](https://marcorocha-nam.github.io/how-i-built-my-e-portfolio/).

The subpage name describes its content rather than using a generic label such as `subpage_1`. GitHub Pages and Jekyll interpret `index.md` as the page content, while the folder name determines the URL path.

### 2. Link the subpage from the homepage

In the root `index.md`, I added a **Projects** section. The section includes a relative Markdown link to `./how-i-built-my-e-portfolio/`, which connects the homepage to this guide.

```markdown
## Projects

Read my guide, [How I Built My GitHub Pages E-Portfolio](./how-i-built-my-e-portfolio/).
```

### 3. Publish and verify the subpage

I committed and pushed `index.md` and the subpage folder to GitHub. In the **Actions** tab, I confirmed that the Pages deployment completed successfully. I then opened the subpage URL and checked that it appeared as an independent page linked from the homepage.

## Screenshots and Resources

The screenshots below document the base theme and the completed Milestone I portfolio.

- The first screenshot shows the unmodified Minimal theme demo.
- The second screenshot shows my personalized portfolio with my name, headshot, and professional sections.

### Resources

- [Minimal theme source repository](https://github.com/pages-themes/minimal)
- [Minimal theme demo](https://pages-themes.github.io/minimal/)
- [GitHub Pages documentation](https://docs.github.com/en/pages)
- [Visual Studio Code Markdown preview](https://code.visualstudio.com/docs/languages/markdown#_markdown-preview)
- [Jekyll pages documentation](https://jekyllrb.com/docs/pages/)
- [Markdown basic syntax](https://www.markdownguide.org/basic-syntax/)

[Back to my portfolio homepage](../)
