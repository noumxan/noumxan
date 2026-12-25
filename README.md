<!-- Header wave -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Noumaan%20Syed&fontSize=48&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Software%20%C2%B7%20Applied%20AI%20%C2%B7%20Security%20%C2%B7%20Automation&descAlignY=58&descSize=18" alt="Noumaan Syed" />
</p>

<!-- Typing animation -->
<p align="center">
  <a href="https://noumaan.vercel.app/">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=900&color=36BCF7&center=true&vCenter=true&width=640&lines=Final-year+CS+%40+Birmingham+City+University;Ex-IT+Automation+Analyst+%40+MSD+Animal+Health;11th+of+4%2C400%2B+%C2%B7+%231+in+UK+%C2%B7+HackerRank+Orchestrate;Hackathon+winner+%C2%B7+FIS+%26+UKFinnovator;Building+privacy+%2B+AI+tools+that+ship" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://noumaan.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-noumaan.site-0f172a?style=for-the-badge&logo=googlechrome&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/noumaan-syed/"><img src="https://img.shields.io/badge/LinkedIn-noumaan--syed-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://devpost.com/noumxan"><img src="https://img.shields.io/badge/Devpost-noumxan-003E54?style=for-the-badge&logo=devpost&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/Based%20in-Birmingham%2C%20UK-2c5364?style=for-the-badge&logo=googlemaps&logoColor=white" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=noumxan&label=Profile%20views&color=36bcf7&style=flat" alt="profile views" />
</p>

---

### 👋 About me

```python
class Noumaan:
    location   = "Birmingham, UK"
    studying   = "BSc Computer Science @ Birmingham City University (final year)"
    experience = [
        "IT Automation Analyst — MSD Animal Health (12-month placement, 2025–26)",
        "Software Engineering Intern — MyOsteopathy (Laravel, subscription systems)",
    ]
    focus      = ["backend systems", "applied AI & LLM evaluation", "privacy & security", "automation"]
    looking_for = "2027 graduate roles & internships in SWE / AI / IT"
```

- 🏢 Spent a year automating enterprise IT for a **global colleague base** at MSD (Merck & Co.)
- 🏆 Hackathon regular: **11th of 4,400+ worldwide and top-ranked in the UK** in HackerRank Orchestrate (Dec 2026), **1st place** at FIS (Digital Wallets) and UKFinnovator, **225th / 4,094** in an earlier Orchestrate edition
- 🔐 Certified in Ethical Hacking, Cyber Threat Management, Data Science and IIBA Business Analysis
- 🎥 Off the keyboard: travel & hiking cinematography

---

### 🚀 Featured projects

<table>
<tr>
<td colspan="2" valign="top">

#### 🎯 [AdVerdict](https://github.com/noumxan/adverdict) &nbsp; <img src="https://img.shields.io/badge/%231%20in%20UK-HackerRank%20Orchestrate-2ec866?style=flat-square" /> <img src="https://img.shields.io/badge/global-11th%20of%204%2C400%2B-36bcf7?style=flat-square" /> <img src="https://img.shields.io/badge/open%20source-MIT-7cf2c4?style=flat-square" />
**Where should the next ad dollar go?** An evidence-grounded AI agent that decides which ads to fund, in which placements and for how much, and explains exactly why. The LLM reads the request, signed contract terms and the actual images and video frames; a deterministic engine does all the maths (cutoff-safe metrics, caps, exact search over signed booking options), so the model can never output a number the code didn't compute. A verifier sends bad plans back for repair, and a separate evaluator that shares no code with the agent tries to break every answer.

📈 **497 PASS · 3 WARN · 0 FAIL** on 500 scored requests (up from 382 / 106 / 12 after hardening) · all 37 worked examples matched · evaluator catches **49/49** mutation types · 38 tests
<br/>`Python` `Anthropic API` `Agents` `Multimodal` `LLM evals` `Optimisation`

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### 🧹 [erasure](https://github.com/noumxan/erasure) · [live app ↗](https://noumxan.github.io/erasure/) &nbsp; <img src="https://img.shields.io/badge/open%20source-MIT-7cf2c4?style=flat-square" /> <img src="https://img.shields.io/github/actions/workflow/status/noumxan/erasure/ci.yml?branch=main&style=flat-square&label=tests" />
**Take your data back.** Open-source web app + CLI for using your GDPR rights: find a company's privacy contact, generate erasure (Art. 17) and access (Art. 15) requests, track the legal one-month deadline the way the ICO calculates it, and audit the company's reply with an explainable rules engine. Local-first: no server, no account, nothing leaves your device.

🧪 34 tests in CI across Python 3.11–3.13 and Node · the Python and JS audit engines run against shared test cases so they can't drift apart · contributions welcome, see the [`good first issue`](https://github.com/noumxan/erasure/labels/good%20first%20issue) labels
<br/>`Python` `JavaScript` `GDPR` `Privacy` `GitHub Actions`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 👻 [Ghost Data Deletion Audit](https://github.com/noumxan/ghost-data-deletion-audit)
Evidence-driven engine that checks whether companies **actually deleted** the personal data they said they did. Deterministic rules engine, log parsing and evidence timing, no LLM calls, backed by reliability, correctness and regression test suites.

🏅 **225th / 4,094** · HackerRank Orchestrate 2026
<br/>`Python` `Data privacy` `Rules engine` `Testing`

</td>
<td width="50%" valign="top">

#### 🧪 [Judge the Agent](https://github.com/noumxan/friendly-meetup-hackathon)
Evaluation harness for a courier's customer-support bot. 25 cases run through deterministic Python checks **plus** an independent LLM judge; PII is stripped inside the tool before the model ever sees it, and a guard blocks promises the bot can't keep.

📈 Pass rate **60% → 72% → 84%** · avg judge score **3.92 → 4.96 / 5**
<br/>`Python` `OpenAI` `LLM evals` `AI safety`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 📊 [Occupancy ML](https://github.com/noumxan/occupancy-ml)
Predicts whether an office is occupied from temperature, humidity, light and CO₂ sensors. Chronological train/test split, `TimeSeriesSplit` tuning, model picked by CV (never the test set), plus ablation and threshold experiments.

🎯 **F1 0.978 · ROC-AUC 0.995** on an unseen test week
<br/>`Python` `scikit-learn` `pandas` `Jupyter`

</td>
<td width="50%" valign="top">

#### 🍫 [Behind the Bite](https://github.com/noumxan/behind-the-bite)
Accessible web app that helps young people discover engineering careers in food manufacturing: from a familiar snack → the engineering inside it → a playable mission → a real career route.

🛠️ Built at the Mondelēz Hackathon 2026 · Vitest test suite
<br/>`Next.js` `TypeScript` `Tailwind` `Motion`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 📱 [Bettr](https://github.com/noumxan/bettr) · [live ↗](https://bettr.vercel.app)
Dashboard for a student social platform integrated with Moodle.

🏆 **1st place** · UKFinnovator Bettr Social Challenge
<br/>`TypeScript` `Next.js`

</td>
<td width="50%" valign="top">

#### 💳 [Rein](https://github.com/CharlieJW-05/Rein) · [live ↗](https://rein-theta.vercel.app)
Digital wallet product built with my team at the FIS × UKFinnovator hackathon.

🏆 **1st place, Digital Wallets** · top 3 overall
<br/>`TypeScript` `Fintech` `Team build`

</td>
</tr>
</table>

<details>
<summary><b>➕ More hackathon builds</b></summary>
<br/>

- 🛡️ **CoSafe**: AI-powered interactive assistant for online safety. Represented BCU in the Microsoft AI Challenge, **top 5 finalist**.
- 🕸️ **EXITGRAPH**: parses a uni email export, graphs every external account tied to it and simulates what breaks when the address expires. Built in 3 hours at Imperial (React, TypeScript, React Flow).

</details>

---

### 🛠️ Tech I work with

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,ts,js,react,nextjs,tailwind,fastapi,laravel,php&perline=9" />
  <br/>
  <img src="https://skillicons.dev/icons?i=mysql,postgres,docker,git,github,linux,azure,vercel,vscode&perline=9" />
</p>

---

### 🐍 Contribution activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/noumxan/noumxan/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/noumxan/noumxan/output/github-snake.svg" />
    <img alt="contribution snake" src="https://raw.githubusercontent.com/noumxan/noumxan/output/github-snake.svg" />
  </picture>
</p>

---

<p align="center">
  <b>Open to 2027 grad roles, internships, open-source and hackathon collabs.</b><br/>
  Hit me up on <a href="https://www.linkedin.com/in/noumaan-syed/">LinkedIn</a> 🤝
</p>

<!-- Footer wave -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" />
</p>
