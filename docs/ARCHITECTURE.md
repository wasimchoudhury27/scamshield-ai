# How ScamShield AI builds a report

[Back to the project](../README.md) · [Server entry point](../server.ts) · [Result type](../src/types.ts)

The browser sends a submission to Express. The server checks the input, scores the evidence and returns one `AnalysisResult` object. The dashboard uses that object for the verdict, evidence timeline, score breakdown and suggested actions.

## From input to report

```mermaid
flowchart TD
    A["Message, email or transcript"] --> B["Text rules"]
    C["Screenshot"] --> D["Gemini text extraction"]
    D --> B
    E["URL"] --> F["Address parser"]
    B --> G["Score and risk level"]
    F --> G
    G --> H{"Gemini explanation available?"}
    H -->|Yes| I["Generated explanation"]
    H -->|No| J["Built-in explanation"]
    I --> K["Report"]
    J --> K
```

| Route | Responsibility |
| --- | --- |
| `POST /api/analyze/message` | Accepts text and optional image data. The [message analyser](../server/analyzers/messageAnalyzer.ts) matches phrases and extracts details such as amounts and links. |
| `POST /api/analyze/url` | The [URL analyser](../server/analyzers/urlAnalyzer.ts) parses the supplied string. It does not load the page, follow redirects or inspect the site's contents. |
| `GET /api/health` | Returns the server status. The `geminiConfigured` flag checks whether an environment value exists. It cannot confirm the key works. |

[App.tsx](../src/App.tsx) selects the route. [InvestigationDashboard.tsx](../src/components/InvestigationDashboard.tsx) renders the response. The same [risk engine](../server/analyzers/riskEngine.ts) scores both routes.

## The job offer example

The short message in the [README](../README.md#try-a-scan) produces three individual signals. The engine also checks which signals appear together.

| Rule applied | Points |
| --- | ---: |
| Upfront fee | 24 |
| Urgent deadline | 16 |
| Recruitment language | 12 |
| Payment and recruitment together | 35 |
| Payment and urgency together | 20 |
| **Raw total** | **107** |

The engine first caps the total at 100. For a payment request combined with recruitment language, it then limits the score to the range 92–98. That is why the report displays **98** even though the individual entries add up to 107.

The risk level also depends on combinations. A payment request with urgency can be marked **Critical** below the usual 75-point threshold. For example, the built-in rental deposit case scores 68 and triggers that rule. Evidence strength summarises how many signals and categories matched. Neither field measures the probability of fraud.

## Where Gemini fits

The [Gemini service](../server/services/geminiService.ts) has two separate jobs.

- **Before scoring a screenshot**, it sends the image for text extraction and visual observations. The extracted text can change which rules match. If extraction fails, the image contents remain unverified even if the interface shows a score.
- **After scoring**, it can send an input excerpt and the matched evidence to Gemini for an explanation. Missing credentials or an unsuccessful request trigger a local explanation. The response field `aiAssisted` describes this explanation step.

The response includes submitted text and extracted details. Use fictional examples when sharing reports, screenshots or bug reports. See the [security policy](../SECURITY.md).

## How to interpret the other views

The [threat feed](../server/services/threatFeedService.ts) returns predefined incidents and metrics. The [map logic](../src/utils/geoIntelligence.ts) uses scenarios associated with risk signals. These views demonstrate how a report could look. They provide no independent evidence about a sender's location or the scanner's accuracy.

The [emergency report service](../server/services/emergencyService.ts) prepares text for review. Generating a draft does not contact a bank, file a complaint or freeze an account.
