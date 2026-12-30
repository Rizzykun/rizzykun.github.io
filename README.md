# rizzykun.github.io

Source for **[rizzykun.github.io](https://rizzykun.github.io)**, the CTF write-ups,
security projects and competition record of **Muhammad Afiq Danial bin Mohd Bacho**
(Rizzykun), a Computer Science student at IIUM specialising in network and
cybersecurity.

## What's on the site

| Section | What it holds |
|---|---|
| [Writeups](https://rizzykun.github.io/writeups/) | CTF solutions, mostly forensics and OSINT, published after each CTF ends |
| [Projects](https://rizzykun.github.io/projects/) | Longer builds, including [LogHunt](https://github.com/Rizzykun/LogHunt) and a context-aware IDPS for web servers |
| [Track Record](https://rizzykun.github.io/timeline/) | Competitions and results, certifications and training |
| [Publications](https://rizzykun.github.io/publications/) | Published papers |
| [Talks & Community](https://rizzykun.github.io/talks/) | Talks, challenge writing and community events |
| [Toolbox](https://rizzykun.github.io/toolbox/) | The tools used across the write-ups |
| [About](https://rizzykun.github.io/about/) | Who runs the site and why |

Highlights: **champion at iHack 2026 and NEXSEC 2026**, and 3rd nationally at
MCMC's NEXSEC 2025 Intervarsity Cyber Forensic Challenge.

## Built with

- [Hugo](https://gohugo.io/) (extended), with the
  [Stack](https://github.com/CaiJimmy/hugo-theme-stack) theme loaded as a Hugo module
- GitHub Actions: every push to `master` builds the site and publishes it to the
  `gh-pages` branch, which GitHub Pages serves

## Run it locally

Requires Hugo extended and Go.

```bash
git clone https://github.com/Rizzykun/rizzykun.github.io.git
cd rizzykun.github.io
hugo server
```

Then open <http://localhost:1313>.

## Repository layout

```
content/writeups/   CTF write-ups, one folder per challenge (page bundles with images)
content/projects/   project pages
content/page/       About, Track Record, Publications, Talks & Community, Toolbox and Search
config/_default/    site configuration (menus, theme parameters, licence)
assets/  static/    images, styles and files served as-is
```

## Licence

- **Code and configuration:** MIT. See [LICENSE](LICENSE). The site is built from
  Jimmy Cai's Hugo Theme Stack starter, whose MIT notice is kept there.
- **Written content** (write-ups, project pages, images in `content/`):
  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), as shown in
  each page's footer. You may share and adapt it for non-commercial use with credit
  and under the same licence.

## Contact

[LinkedIn](https://www.linkedin.com/in/muhammad-afiq-danial-bin-mohd-bacho-01b177271/) ·
[GitHub](https://github.com/Rizzykun)
