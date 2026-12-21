<!-- VINTAGE HEADER BANNER -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1A1816,50:3B332B,100:8C6D46&height=210&section=header&text=VENKATARAMANA%20POOJARI&fontSize=42&fontColor=F4EFE6&animation=fadeIn&fontAlignY=38&desc=Data%20Science%20%C2%B7%20Machine%20Learning%20%C2%B7%20AI%20Engineering&descAlignY=58&descSize=16" width="100%" />
</p>

<!-- ANIMATED TYPEWRITER SUBTITLE -->
<p align="center">
  <a href="https://github.com/Poojarivenkataramana">
    <img src="https://readme-typing-svg.demolab.com?font=Courier+Prime&weight=700&size=20&duration=3000&pause=1000&color=C8A97E&center=true&vCenter=true&width=650&lines=Building+Grounded+RAG+%26+LLM+Systems;Turning+Raw+SQL+Data+into+Intelligence;Python+%C2%B7+PostgreSQL+%C2%B7+FastAPI+%C2%B7+Deep+Learning;Hyderabad%2C+India+%E2%80%94+Open+to+Opportunities" alt="Typing SVG" />
  </a>
</p>

<!-- SOCIALS & PROFILE VIEWS -->
<p align="center">
  <a href="https://www.linkedin.com/in/venkat-poojari">
    <img src="https://img.shields.io/badge/LinkedIn-1A1816?style=for-the-badge&logo=linkedin&logoColor=C8A97E" />
  </a>
  <a href="https://github.com/Poojarivenkataramana">
    <img src="https://img.shields.io/badge/GitHub-1A1816?style=for-the-badge&logo=github&logoColor=C8A97E" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=Poojarivenkataramana&label=PROFILE+VIEWS&color=8C6D46&style=for-the-badge" alt="Profile Views" />
</p>

---

### 🏛️ About Me

```yaml
name: Generate Contribution Snake

on:
  # Runs automatically every 24 hours
  schedule:
    - cron: "0 0 * * *"

  # Allows manual trigger from the Actions tab
  workflow_dispatch:

  # Runs on push to the main branch
  push:
    branches:
      - main

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    timeout-minutes: 10

    steps:
      - name: Generate github-contribution-grid-snake.svg
        uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-contribution-grid-snake.svg?palette=github-light&color_snake=#8C6D46
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark&color_snake=#C8A97E

      - name: Push snake SVGs to the output branch
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
