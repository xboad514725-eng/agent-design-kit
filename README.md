# Agent design + motion kit

Saved from two TikToks Mahmoud forwarded on 22 Dec 2026. Everything below was checked against GitHub / the live sites the same day.

## 1. Seven GitHub tools that stop AI-built sites looking generic

Video: [@3bdalr7man_ai](https://www.tiktok.com/@3bdalr7man_ai/video/7700593655999941940) — "ابحث عنها في GitHub وعطيها وكيلك".

| # | Tool | Repo | What it does | Install |
|---|------|------|--------------|---------|
| 1 | Taste Skill | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | Gives the coding agent art direction: picks a layout direction, writes copy, checks the result in a browser. | `npx skills add Leonxlnx/taste-skill --skill design-taste-frontend` |
| 2 | Impeccable | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Design vocabulary + reviewer for the agent: `critique`, `audit`, `polish`, `bolder`, `quieter`, `animate`, `overdrive`. 63 rules that flag "AI slop". | `npx impeccable install`, then `/impeccable init` |
| 3 | Designlang | [Manavarya09/design-extract](https://github.com/Manavarya09/design-extract) | Reads any live site's design system and emits tokens (Tailwind, Figma, CSS, shadcn). | `npx designlang https://example.com` |
| 4 | React Bits | [DavidHDev/react-bits](https://github.com/DavidHDev/react-bits) | 200+ animated, interactive React/Next components you can drop in. | shadcn CLI: `npx shadcn@latest add "https://reactbits.dev/r/<Component>"` |
| 5 | GSAP Skills | [GreenSock/gsap-skills](https://github.com/GreenSock/gsap-skills) | Official GreenSock agent skills: ScrollTrigger, timelines, correct GSAP patterns. GSAP and every plugin are now free, including commercial use. | `npx skills add https://github.com/greensock/gsap-skills` |
| 6 | Transitions.dev | [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev) | 43+ crafted UI transitions (card resize, notification badge, menu dropdown, text reveals) + an "agent is generating this UI" effect. | `npx transitions-dev add --free` or `npx skills add Jakubantalik/transitions.dev` |
| 7 | Playwright CLI | [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) | Lets the agent open the page it just built, screenshot it, inspect selectors, record the flow. | `npm install -g @playwright/cli@latest` then `playwright-cli screenshot` |

Notes:
- Items 1, 2, 5, 6 install as agent skills (`npx skills add ...`); 3, 7 are CLIs; 4 is a component library.
- Star counts shown in the video are the creator's illustrations, not checked here.
- `npx skills add` works with Claude Code, Cursor, Codex, Windsurf, Copilot and 40+ other agents.

## 2. Four no-code motion sites

Video: [@uiux.elsaey](https://www.tiktok.com/@uiux.elsaey/video/7718603589970660628).

| Site | What it is | Account |
|------|-----------|---------|
| [spline.design](https://spline.design) | 3D scenes you build in the browser and embed in a site | created 22 Dec 2026 (boadb70@gmail.com) |
| [unicorn.studio](https://www.unicorn.studio) | No-code animated effects and backgrounds, embeddable | created 22 Dec 2026 (boadb70@gmail.com) |
| [rive.app](https://rive.app) | Interactive animation that reacts to hover, click, scroll | created 22 Dec 2026 (boadb70@gmail.com) |
| [lottiefiles.com](https://lottiefiles.com) | Thousands of ready-made Lottie animations for icons and loaders | already had an account |
