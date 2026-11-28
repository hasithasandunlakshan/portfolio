# Portfolio Content Management Guide

All content is managed through markdown files in the `/data` folder. Edit these files to update your portfolio.

## 📁 Content Files

### `data/profile.md`
Your basic profile information displayed in the sidebar.

```markdown
## Name
Your Full Name

## Eyebrow
short tagline · another tagline

## Role
Your role description and brief bio

## Location
City, Country

## Photo
images/me.jpeg

```

### `data/contact.md`
Contact links in the sidebar.

```markdown
## GitHub
https://github.com/username

## LinkedIn
https://www.linkedin.com/in/username

## Email
your@email.com

## Phone
+1234567890
```

### `data/experience.md`
Work experience entries.

```markdown
## Job Title
company: Company Name
date: Jan 2024 – Present
location: City

- Achievement with **bold text**
- Another point with `code`
- Third achievement

stack: Tech · Stack · Here

---
```

### `data/education.md`
Educational background.

```markdown
## Degree Title
institution: University Name
date: Year – Year
location: City

- Details about your education
- More details

---
```

### `data/projects.md`
Personal and client projects. The showcase numbers entries automatically. Each row opens a dedicated detail view using the same data; keep full descriptions and achievements here. Dates are optional and display as “Date not specified” when absent.

```markdown
# Personal Projects

## Project Name
category: Full-stack Engineering
summary: A short one-sentence overview for the numbered showcase.
role: Software Engineer
date: Jan 2024 – Jun 2024
stack: Next.js · TypeScript · PostgreSQL
link: https://project.com
repo: https://github.com/user/repo
blog: https://blog.example.com/project-name
image: images/projects/project.png
details: projects/project-name/

- Built **feature one** with important details
- Implemented **feature two**

---

# Client Work

## Client Project Name
stack: React · Node.js
link: https://client-project.com
image: images/projects/client.png

Brief description of the project and what you delivered.

---
```

### `data/skills.md`
Your technical skills organized by category.

```markdown
## Languages
JavaScript, TypeScript, Python

## Frontend
React, Next.js, Vue.js

## Backend
Node.js, Express, NestJS

---
```

### `data/opensource.md`
Open source contributions with a showcase iframe at the end.

```markdown
intro: Your intro text about open source contributions

link: https://your-contributions-page.com
linkText: View all contributions

showcaseIframe: https://hasithasandunlakshan.github.io/.opensource/

---

## owner/repository
status: merged

Description of your contribution and what you fixed or added.

---
```

**Note:** The `showcaseIframe` field displays ONE iframe at the bottom of the section showing your full opensource showcase website. Individual contributions are listed as simple text items above it.

## 🎨 Formatting

### Bold text
Use `**text**` for bold: **important feature**

### Code
Use `` `code` `` for inline code: `app.tortil.com`

### Lists
Start lines with `- ` for bullet points

## 🖼️ Images

Place images in:
- Profile photo: `images/`
- Project screenshots: `images/projects/`

Reference them as: `images/projects/myproject.png`

## 🚀 Local Development

Since the portfolio loads markdown files dynamically, you need a local server:

```bash
# Python 3
python3 -m http.server 3000

# Node.js (if you have npx)
npx serve

# PHP
php -S localhost:3000
```

Then open: http://localhost:3000

## 📝 Tips

1. **Keep it updated** - Edit markdown files as you complete new projects
2. **Use sections** - Separate entries with `---` 
3. **Be specific** - Use concrete achievements and metrics
4. **Test locally** - Always preview changes before pushing
5. **Optimize images** - Compress screenshots for faster loading
