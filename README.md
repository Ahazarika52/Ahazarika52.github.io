# Ahazarika52.github.io
SDET Portfolio

# Anshuman Prasad Hazarika · SDET Portfolio

**Live site:** https://ahazarika52.github.io/

The personal portfolio of a Test Automation Engineer (SDET) who works with Playwright, TypeScript and AI-assisted QA. It's one interactive page, styled after a Playwright test report: the career "runs" as a spec file, and every line passes.

## What's on the page

| Section | What it shows |
| --- | --- |
| **Hero** | Name, role, key numbers (3+ years, 70% of a Katalon suite migrated, 3 biologics workflows, 12+ branches), and a terminal-style test run with a pass ring |
| **About** | Professional summary and an "at a glance" panel |
| **Skills** | 8 skill groups: test automation, frameworks, API and DB testing, auth and data, performance, AI-assisted testing, tools, and testing types |
| **Experience** | Timeline covering Elucidata (client: Pfizer), AIG Foods and Folkstate Travels |
| **Projects** | AI-Assisted Playwright Test Automation, and qa-v4, a four-phase AI QA agent |
| **Education and certifications** | B.Tech (Tezpur Central University), plus Playwright, Katalon, Selenium and SDLC certifications |
| **Contact** | Email, phone, LinkedIn and GitHub, with a one-click "Copy email" button |

## Interactive features

- **Replayable test run.** "Run again" replays `career.spec.ts` line by line while the pass ring fills from 0/9 to 9/9.
- **Clickable tests.** Clicking any passing line jumps to the job or project behind it.
- **Skill search.** Type in the search box to filter skills, for example `Oracle` or `JMeter`.
- **"Where I used it".** Clicking a skill chip highlights every resume bullet that mentions it and lists them so you can jump to each one.
- **qa-v4 route diagram.** Click Source › UI › REST › Oracle to see what the agent does at each stop, or press "Trace" to animate the whole route.
- **Active navigation.** The menu underlines the section you're reading.
- **Responsive, with light and dark modes.** It works from phones to large desktops and follows the visitor's system light or dark setting. Animations are turned off for visitors who prefer reduced motion.

## Tech

- One self-contained `index.html` file, with no build step and no dependencies
- Plain HTML, CSS and vanilla JavaScript
- Google Fonts: Outfit, Inter and JetBrains Mono
- Hosted on GitHub Pages

## Run it locally

```bash
git clone https://github.com/Ahazarika52/Ahazarika52.github.io.git
cd Ahazarika52.github.io
# Open the file directly in a browser…
open index.html          # macOS  (Windows: start index.html)
# …or serve it locally
npx serve .              # or: python3 -m http.server 8000
```

## Update the site

1. Edit `index.html`. Most content lives in arrays near the bottom of the file: `runLines`, `skills`, `jobs`, `certs` and `stops`.
2. Commit and push to `main`, or upload the new file on GitHub with **Add file › Upload files**.
3. GitHub Pages redeploys automatically within 1 to 2 minutes.

## Contact

- Email: ahazarika52@gmail.com
- LinkedIn: [anshuman-prasad-hazarika](https://linkedin.com/in/anshuman-prasad-hazarika-69984111b)
- GitHub: [Ahazarika52](https://github.com/Ahazarika52)
