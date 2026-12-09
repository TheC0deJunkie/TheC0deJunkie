<h1 align="center">Shaun Madondo</h1>

<p align="center">
  <b>Developer and product designer in Durban, South Africa</b><br>
  I build real products end to end, from the first sketch to paying users.
</p>

<p align="center">
  <a href="https://thec0dejunkie.github.io/portfolio/os.html"><b>Portfolio, in 3D</b></a>
  &nbsp;&nbsp;
  <a href="https://wa.me/27680815781">WhatsApp</a>
  &nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/khulekani-shaun-mpanza1">LinkedIn</a>
  &nbsp;&nbsp;
  <a href="mailto:iamshaunmadondo@gmail.com">Email</a>
</p>

<p align="center">
  <a href="https://thec0dejunkie.github.io/portfolio/os.html"><img src="https://raw.githubusercontent.com/TheC0deJunkie/portfolio/main/img/roadquest-3d.png" width="720" alt="Road Quest, a 3D copy of Pietermaritzburg's roads"></a>
</p>

## About

I've been building software since 2017, starting in grade 10, all of it self-taught. I design the
product and build the whole thing: front end, back end, payments, infrastructure and tests. Most of
it is for South African businesses and communities, and a lot of it runs inside WhatsApp, because
that's the app people here already have open.

Source for client work and live products stays private, so each project below links to a public
write-up: what it is, why it's built that way, and the stack. Two things are open with full source,
[whatsapp-bot-template](https://github.com/TheC0deJunkie/whatsapp-bot-template) and
[webapp-template](https://github.com/TheC0deJunkie/webapp-template), both pulled out of production
apps.

## Five products

| Product | What it is | Stack |
| --- | --- | --- |
| [**Road Quest**](https://github.com/TheC0deJunkie/roadquest) | K53 learner's licence app. Lessons, past papers and a 3D copy of Pietermaritzburg's real roads, built from open map data, in a phone browser. Live and taking payments. | Next.js, three.js, OpenStreetMap, Vercel |
| **Construction Agents** | Back-office AI agents for a construction company. Email one, or send it a WhatsApp voice note, and it does the work and waits for a person to press Send. In invite-only testing with its first customer. | Python, FastAPI, Postgres, Next.js, Docker |
| [**Kept In Print**](https://github.com/TheC0deJunkie/kept-in-print) | Turns a WhatsApp chat export into a printed keepsake book, laid out the way it looked on the phone. Live and selling. | Next.js, Firebase, Paystack, Puppeteer |
| [**callCash**](https://www.npmjs.com/package/callcash) | One function call for South African payments: Yoco, Netcash, Paystack or Peach, with every result coming back as the same verified event. On npm, MIT. | TypeScript, Node.js, Supabase |
| [**Givvy**](https://github.com/TheC0deJunkie/begivvy) | WhatsApp-native birthday reminders and gifting, built as a social graph rather than a calendar bot. | TypeScript, Prisma, Postgres, Twilio, Gemini |

## More work

| Project | What it is | Stack |
| --- | --- | --- |
| [**Tholakala**](https://github.com/TheC0deJunkie/tholakala-platform) | Missing-persons and lost-property platform for the Ebuhleni pilgrimage. Steward console, offline-tolerant PWA, Flutter field app, and a found-child flow that never publishes a child's details. | Next.js, Neon Postgres, Twilio |
| [**KwaMnquhe**](https://github.com/TheC0deJunkie/kwamnquhe) | Grocery storefront, offline-first POS and the Mnquhe Card prepaid wallet, for a shop starting from a shipping container. | Next.js, Preact PWA, Supabase, Dexie |
| [**EazyHR**](https://github.com/TheC0deJunkie/eazyhr) | Multi-tenant HR and payroll over one WhatsApp contact, with SARS PAYE, UIF and BCEA leave rules. No longer maintained. | React, Express, Supabase, Twilio |
| [**Riverrr**](https://github.com/TheC0deJunkie/riverrr-fintech) | A credit-builder design project: twelve bureau stamps toward a credit record. A concept build, not a licensed product. | Next.js, Drizzle ORM, Neon Postgres |

### Client and agency work

| Project | What it is | Stack |
| --- | --- | --- |
| [**Kwandengezi Medical Centre**](https://github.com/TheC0deJunkie/kwandengezi-medical-centre) | Practice website with local SEO, plus a one-question-at-a-time patient form builder. | Next.js 14, Neon Postgres |
| [**Practice mail console**](https://github.com/TheC0deJunkie/practice-mail-console) | A usable front end over DirectAdmin so staff manage mailboxes without touching Roundcube. | Next.js, IMAP, SMTP, DirectAdmin API |
| [**Konvrg**](https://github.com/TheC0deJunkie/konvrg-site) | Marketing site for WhatsApp-based business systems. | Next.js 16, Tailwind |
| **Citi Ad Agency** | Web design agency, since exited. Sites for Zerny Experiential, Nova College, Harmattan Renewables, WindAC (SAWEA / Windaba), Boston Private, Hamptons, Hartford House Preparatory and Harrington Primary, no longer maintained by me. | WordPress, HTML, CSS, JS |

### Built to learn

| Project | What it is | Stack |
| --- | --- | --- |
| **llm-from-scratch** | A GPT built twice: first in NumPy with hand-written reverse-mode autodiff, then on PyTorch tensors. Copy the first one's weights across and the logits agree to 9e-08. | NumPy, PyTorch |
| **aviator-rng-lab** | A falsifiable experiment on whether a live crash game's outcomes carry any structure, set up so a negative result is believable. | Python, pandas |

## How I build

Next.js by default, with Tailwind and shadcn/ui almost every time. Auth is one of the few things I'd
rather write myself than plug in. Prices, copy and config live in JSON as a single source of truth.
Anything that runs at a till or in a crowd is built offline-first. I also run the hosting, DNS, mail
(SPF, DKIM, DMARC) and Google Workspace behind the products I maintain. I work daily with Claude Code,
GitHub Copilot and Codex, and run self-hosted models when the data shouldn't leave the building.

![Next.js](https://img.shields.io/badge/Next.js-000?logo=nextdotjs&logoColor=fff)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=fff)
![three.js](https://img.shields.io/badge/three.js-000?logo=threedotjs&logoColor=fff)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-06B6D4?logo=tailwindcss&logoColor=fff)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=fff)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=fff)
![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=fff)
![PostgreSQL](https://img.shields.io/badge/Postgres-4169E1?logo=postgresql&logoColor=fff)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=fff)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=fff)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=000)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=fff)
![Vercel](https://img.shields.io/badge/Vercel-000?logo=vercel&logoColor=fff)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=fff)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=fff)
![Twilio](https://img.shields.io/badge/Twilio-F22F46?logo=twilio&logoColor=fff)
![WhatsApp](https://img.shields.io/badge/WhatsApp%20Cloud%20API-25D366?logo=whatsapp&logoColor=fff)
![Paystack](https://img.shields.io/badge/Paystack-011B33?logo=paystack&logoColor=fff)

## Contact

Open to roles, freelance and contract work, and founders who need one piece built well. WhatsApp is
the fastest way to reach me.

- [Portfolio, in 3D](https://thec0dejunkie.github.io/portfolio/os.html): my desk in Durban, click the screen
- [+27 68 081 5781](https://wa.me/27680815781) on WhatsApp
- [iamshaunmadondo@gmail.com](mailto:iamshaunmadondo@gmail.com)
- [linkedin.com/in/khulekani-shaun-mpanza1](https://www.linkedin.com/in/khulekani-shaun-mpanza1)
