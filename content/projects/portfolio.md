---
title: "Portfolio-as-Code CI/CD Pipeline"
date: 2026-12-07
type_badge: "Personal Project"
---

**Source Code:** [github.com/VladislavZ-dev/portfolio](https://github.com/VladislavZ-dev/portfolio)

## What It Is & Why I Built It

As time went on, I started to realize that I've worked with more and more technologies, so much so that it becomes difficult to keep track of everything. Because of that, I decided it would be a great idea to create a portfolio of my work: a collection of everything I've built since the start of my career. With it, it's a lot easier to show who I am, because showing something visual is much more impactful than just telling about it.

For this project, I wanted something simple and easy to maintain and update. Instead of spinning up a heavy web framework or paying for hosting and a database I didn't need, I treated this portfolio like production infrastructure: **a zero-cost, version-controlled static site backed by an automated security pipeline**.

I had two goals in mind: to build a fast, readable home for my projects that gets out of the way of the technical details, and to make the underlying delivery pipeline automatic so there's no need for me to manually deploy anything. As you can see, it ended up becoming a mini **DevSecOps project**.

## Architecture & Tech Stack

Everything on this site runs without a traditional backend database or runtime server:

- **Single Source of Truth:** Every single page here is stored directly in the GitHub repository. It works as a source of truth and a datastore at the same time. All it takes to add a new page is to commit it to GitHub.
- **Static Site Generator (Hugo):** When I want to add a new project to the list, I don't have to manually write any HTML or CSS. What a hassle. Instead, I can quickly write a Markdown file with all the content I need, and Hugo takes care of translating that into HTML. It's simple, direct to the point, and there's no dependency bloat anywhere.
- **Hosting on the Web (Cloudflare):** To host this site, I didn't want anything fancy. At its core, this is just a static site, a bunch of HTML pages with no functionality beyond page navigation. Knowing that, I went for something straightforward for hosting: Cloudflare Workers Static Assets on a free `workers.dev` subdomain.

## Content-as-Data Workflow

GitHub acts as the single source of truth for the entire site. Adding a new project here doesn't require touching HTML, CSS, or deployment dashboards. All I have to do is:

1. Create a new `.md` file inside `content/projects/` with a few frontmatter fields (`title`, `date`, `type_badge`), and write whatever I want in the body. You can actually go see this exact page in its Markdown form here: [github.com/VladislavZ-dev/portfolio/.../portfolio.md](https://github.com/VladislavZ-dev/portfolio/blob/main/content/projects/portfolio.md).
2. If I want to include any images or videos, I drop them into the `static/` folder so they can be rendered directly from Markdown.
3. When I'm done, I commit the new `.md` file to a branch other than `main` (I usually use `dev`). After that, I just open a Pull Request and the pipeline starts running.
4. <a id="preview-step"></a>When the pipeline finishes, I get a live preview link to see how my portfolio looks before deploying anything to production. That way, I can double-check the layout and tweak anything to my liking.
5. Once I'm satisfied with everything, I merge the Pull Request into `main`, and voilà, the portfolio is deployed straight to production (the very site you're reading right now).

## The DevSecOps CI/CD Pipeline

Here is what actually happens behind the scenes in my **GitHub Actions** pipeline (`.github/workflows/deploy.yml`) every time I push code:

1. **Locked-Down Permissions:** I didn't want the pipeline having more access than it actually needs. The workflow restricts the default `GITHUB_TOKEN` to only what's required (`contents: read`, `deployments: write`, `pull-requests: read`), and it talks to Cloudflare using a scoped API token tied strictly to this single Worker.
2. **Secret Scanning with Gitleaks:** Since I'm going to be writing about real enterprise security work here (sanitized, of course), I wanted a safety net so I never accidentally leak an internal URL, token, or config. On every Pull Request and push, **Gitleaks** scans the entire Git commit history (`fetch-depth: 0`) before anything is allowed to move forward.
3. **Building the Site:** Once Gitleaks gives the green light, Hugo compiles all the Markdown files into a minified `public/` folder and passes that output straight to the deployment step.
4. **PR Previews & Production Deploys:** If I open a Pull Request, Wrangler uploads the build to a temporary preview URL on Cloudflare so I can click around and verify everything looks right. As soon as I merge that PR into `main`, it deploys the exact same build straight to production.

Here is an example of the preview URL generated automatically by my pipeline (as mentioned in step 4 of the Content-as-Data Workflow):

![Automated Pull Request Preview URL](/images/portfolio/preview_url.png)