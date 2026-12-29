<h1 align="center">ScamShield AI</h1>

<p align="center">
  A prototype that highlights the warning signs in job offers, payment requests and suspicious links.
</p>

<p align="center">
  <a href="https://ai.studio/apps/6fa46430-2d83-427e-80c6-0b93f0fa3622"><strong>Open in Google AI Studio</strong></a> ·
  <a href="#try-a-scan">Try a scan</a> ·
  <a href="#run-locally">Run locally</a> ·
  <a href="docs/ARCHITECTURE.md">How scoring works</a>
</p>

A recruiter offers you a job without an interview. To get your laptop, you have two hours to pay a “refundable” ₹4,999 fee. **Which parts of that message should make you pause?**

ScamShield AI points to the words that triggered each warning. You can inspect the evidence, see how the score was calculated and decide what to verify before responding.

![ScamShield AI flags a fictional job offer asking for ₹4,999 and shows a critical risk score of 98 out of 100.](docs/images/job-offer.png)

## Try a scan

Choose **Message**, paste this fictional offer and select **Analyze Threat**. You can run this example locally without an API key.

> Your job offer is ready. No interview required. Pay a refundable security fee of ₹4,999 within 2 hours to receive your laptop.

Open **Threat Categories**. The scanner picked up three clues in this example.

| Clue | What to question |
| --- | --- |
| “No interview required” | How did the employer select a candidate? |
| “Refundable security fee” | Why does the applicant have to pay before starting work? |
| “Within 2 hours” | Does the deadline leave time to check who sent the offer? |

The rules give this combination **98/100**. The score reflects how heavily the rules weigh these clues. It cannot tell you the probability of fraud. [See the calculation](docs/ARCHITECTURE.md#the-job-offer-example).

<details>
<summary><strong>See the three signals in the report</strong></summary>

![The report groups the evidence into an upfront payment, time pressure and recruitment language.](docs/images/risk-signals.png)

</details>

### Explore the sample library

Choose **New Scan**, then **Try Real Scam Samples**. Each card runs an investigation using the [built-in examples](src/data/demoScenarios.ts). Try the rental case next. See which of the same warnings appear when someone asks for a deposit before a property viewing.

![Four samples cover a job offer, a rental deposit, a payment link and an appointment letter.](docs/images/sample-cases.png)

## What the scanner checks

| Input | What happens |
| --- | --- |
| Message, email or call transcript | Text rules flag patterns such as payment demands, time pressure and requests for credentials. The voice tab accepts written transcripts. |
| URL | The scanner parses the address and checks the hostname, subdomains and path without opening the destination. |
| Screenshot | With Gemini configured, the server asks it to extract text and describe visual clues. The text then goes through the same scoring rules. |

The server calculates the score using [TypeScript rules](server/analyzers/riskEngine.ts). Google Gemini can help explain the result. Without a key, text and URL scans use built-in explanations. Image reading requires a working Gemini connection.

> [!IMPORTANT]
> Use fictional or redacted examples. Leave out passwords, one-time codes, bank details and private documents. When Gemini is enabled, submitted content can be sent to Google. A low score cannot establish that a sender or site is genuine. Verify important requests through an independent contact.

## Run locally

Use [Node.js](https://nodejs.org/) and [Bun](https://bun.sh/). The demo was tested with Node.js 24 and Bun 1.5.

```bash
git clone https://github.com/wasimchoudhury27/scamshield-ai.git
cd scamshield-ai
bun install --frozen-lockfile
node --import tsx server.ts
```

Open [localhost:3000](http://localhost:3000). The [health endpoint](http://localhost:3000/api/health) reports whether a key is configured.

<details>
<summary><strong>Enable Gemini or check the build</strong></summary>

For image reading and AI explanations, create a local `.env` using [.env.example](.env.example) as a guide. Set `GEMINI_API_KEY` to your [Google AI Studio key](https://aistudio.google.com/apikey), then restart the server. Keep the key on the server and out of Git.

Run these checks from the project directory.

```bash
bun run lint
bun run build
```

The first command checks TypeScript. The second builds the Vite frontend and bundles the Express server with esbuild.

</details>

## Inside the prototype

The interface uses **React 19, TypeScript and Tailwind CSS**. **Express** handles scans. **D3** and **TopoJSON** support the map visualisations.

- [Investigation console](src/components/InvestigationConsole.tsx) collects the input and [the dashboard](src/components/InvestigationDashboard.tsx) displays evidence and next steps.
- [Analysis pipeline](docs/ARCHITECTURE.md) explains the API, scoring rules, AI fallback and data flow.
- [Threat Radar and benchmark data](server/services/threatFeedService.ts) use preset examples. The displayed metrics are illustrative. The map cannot locate a sender, and the report tools only draft documents.

A useful next step is to test the rules against labelled examples, including ordinary job offers and genuine payment reminders, and measure false alarms as well as missed cases.

[Contribution guide](CONTRIBUTING.md) · [Security policy](SECURITY.md)

---

**[Wasim Choudhury](https://github.com/wasimchoudhury27)** · Also built [LIVORA](https://github.com/wasimchoudhury27/livora-smart-living), a prototype for finding a hostel and managing daily life there.
