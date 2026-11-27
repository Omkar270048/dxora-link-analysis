# Dxora Link Analysis API

A FastAPI service that accepts a public website URL, extracts useful page content, sends it to Google Gemini, and returns structured competitor, search-query, SEO, service, and target-audience insights.

The API is available at `POST http://localhost:4000/link-analysis` and interactive Swagger documentation is available at `http://localhost:4000/docs`.

## Features

- Validates HTTP and HTTPS URLs.
- Rejects private, loopback, link-local, reserved, local-network, and malformed addresses.
- Revalidates every redirect to reduce SSRF risk.
- Fetches HTML with a 15-second timeout and follows up to five redirects.
- Removes scripts, styles, and other non-content elements.
- Extracts the title, meta description, headings, and cleaned page text.
- Limits extracted text to 12,000 characters for efficient LLM usage.
- Uses Gemini structured output (`response_schema`) to return valid, typed JSON.
- Limits search queries and services to five items.
- Clearly marks competitor and inferred service information as suggestions or inferred content.
- Never reports invented search-volume or ranking data.

## Technology Stack

- Python 3
- FastAPI and Pydantic
- Uvicorn
- HTTPX
- Beautiful Soup
- Google Gemini via `google-genai`
- python-dotenv
- pytest

## Project Structure

```text
app/
  main.py                  # FastAPI application and endpoint
  config.py                # Environment configuration
  schemas.py               # Request and response models
  services/
    website_extractor.py   # URL fetching and content extraction
    llm_service.py         # Gemini API integration
    analysis_service.py    # Response assembly
    competitor_service.py  # Competitor helper logic
  utils/
    validators.py          # URL and SSRF protection
tests/
  test_link_analysis.py
.env.example
requirements.txt
README.md
project.md
```

## Setup

### 1. Create a virtual environment

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```powershell
py -m pip install -r requirements.txt
```

### 3. Configure Gemini

Create a project-root `.env` file:

```powershell
Copy-Item .env.example .env
```

Example configuration:

```dotenv
APP_NAME=Link Analysis API
GEMINI_API_KEY=your-gemini-api-key
GEMINI_MODEL=gemini-3.1-flash-lite
```

`GEMINI_API_KEY` is required. `GEMINI_MODEL` defaults to `gemini-3.1-flash-lite` when it is not set. Restart the server after changing `.env`.

The application loads `.env` from the project root, not from the server's current working directory.

## Run the API

```powershell
py -m uvicorn app.main:app --host 0.0.0.0 --port 4000
```

Open `http://localhost:4000/docs` for the interactive API.

## API Usage

### Request

```http
POST /link-analysis
Content-Type: application/json
```

```json
{
  "url": "https://example.com"
}
```

PowerShell example:

```powershell
$body = @{ url = "https://example.com" } | ConvertTo-Json
Invoke-RestMethod `
  -Uri "http://localhost:4000/link-analysis" `
  -Method Post `
  -ContentType "application/json" `
  -Body $body
```

## Response Sections

A successful response contains:

1. **Competitor analysis**
   - Brand overview and category
   - Main products and services
   - Competitors and their strengths and weaknesses
   - Brand strengths and competitive advantages
   - Market-positioning opportunities

2. **Target search queries**
   - Up to five natural-language queries
   - Google, Facebook, Instagram, LinkedIn, or X platform
   - Search intent, business relevance, and target audience

3. **SEO improvements**
   - Primary, secondary, long-tail, and business keywords
   - Recommended SEO title and title structure
   - Meta description
   - Supporting content such as landing pages, FAQs, and articles

4. **Top services**
   - Up to five services
   - Target industry and customer
   - Main benefit
   - Whether the service was extracted or inferred

5. **Target audience**
   - Primary and secondary audiences
   - Industries and business types
   - Customer profiles and geographic focus
   - Customer needs, interests, and recommended segments

Example response shape:

```json
{
  "success": true,
  "website": "https://example.com",
  "brand": {
    "name": "Example",
    "category": "Example category",
    "summary": "Example business summary"
  },
  "analysis": {
    "competitor_analysis": {
      "brand_overview": "A grounded brand overview",
      "main_category": "Example category",
      "main_products_services": [],
      "competitors": [],
      "strengths": [],
      "weaknesses": [],
      "competitive_advantages": [],
      "opportunities": []
    },
    "target_search_queries": [],
    "seo_improvements": {
      "primary_keyword": "",
      "secondary_keywords": [],
      "long_tail_keywords": [],
      "business_keywords": [],
      "recommended_title": "",
      "improved_title_structure": "",
      "meta_description": "",
      "supporting_content": []
    },
    "top_services": [],
    "target_audience": {
      "primary_audience": [],
      "secondary_audience": [],
      "industries": [],
      "business_types": [],
      "customer_profiles": [],
      "geographical_focus": [],
      "customer_needs": [],
      "customer_interests": [],
      "recommended_segments": []
    }
  }
}
```

The JSON above is an illustrative shape; actual values are generated from the submitted website.

## Gemini Model Selection

### Why Gemini is the recommended provider

Gemini is used in this project because it provides a strong balance of:

- **Cost efficiency:** Flash-class models are designed for high-volume, latency-sensitive tasks.
- **Response speed:** The Flash Lite tier is suitable for short analysis requests and low-latency API responses.
- **Structured output:** Gemini supports JSON-mime output and Pydantic-compatible response schemas through `google-genai`.
- **Context capacity:** Gemini models are designed to process long website text without a retrieval pipeline for this use case.
- **Low operational complexity:** One provider and one API integration are enough for extraction-to-analysis generation.
- **Analytical quality:** It can identify a brand's category, services, audience, positioning, competitors, and SEO opportunities from grounded page content.

The default is `gemini-3.1-flash-lite`. This model is a better fit than a large general-purpose model here because the task is a constrained, structured analysis of cleaned text rather than open-ended reasoning. It reduces cost and latency while preserving enough language understanding for useful business and SEO output. A larger Gemini model can be selected by setting `GEMINI_MODEL` if higher-quality analysis is measured to justify the extra cost.

### Provider comparison

| Model or provider | Strength | Trade-off | Suitability |
|---|---|---|---|
| **Google Gemini Flash Lite** | Low latency, low cost, large context, native structured JSON | Less reasoning depth than a flagship model | **Recommended default** |
| Google Gemini Flash | Stronger general reasoning, still cost-efficient | Usually costs more and can be slightly slower than Flash Lite | Optional quality upgrade |
| OpenAI GPT-4o-mini-class model | Good extraction and structured generation | Separate SDK/API setup and provider-specific output validation | Alternative fallback |
| Anthropic Claude Haiku-class model | Strong concise analysis and instruction following | Pricing and latency can vary; structured JSON may need tighter post-validation | Alternative fallback |

Model names, live pricing, quotas, and capabilities change. Confirm the exact model identifier and current pricing in the provider's official documentation before production deployment. The README does not present unmeasured benchmarks or fixed prices as guaranteed results.

### Cost and performance estimates

The extractor sends at most 12,000 characters of cleaned text, plus a fixed prompt and system instruction. A practical planning estimate is:

- **Input:** approximately 3,000 to 8,000 tokens per analysis, depending on page density and language
- **Output:** approximately 1,500 to 3,500 tokens for the complete structured response
- **Response time:** should be measured on the deployed region and API tier; latency is typically dominated by the website fetch and model-generation steps
- **API cost:** calculate as `input tokens × input price` + `output tokens × output price`, using the live Gemini pricing page

Test multiple public websites and record actual token usage, response time, HTTP status, and cost. Use those measurements rather than assuming one model is universally fastest or most accurate.

### Cost optimization

- Keep the extracted text at a bounded size and remove script, style, navigation, and duplicate content.
- Use a Flash Lite model for ordinary requests.
- Cache results for an appropriate period before re-analyzing unchanged URLs.
- Use one structured generation call rather than separate calls for each response section.
- Limit prompt and output complexity.
- Add retry backoff only for transient provider or network failures.
- Use a larger or fallback model only when measured quality is insufficient.
- Store API usage metrics to compare cost per completed analysis.

## Security and Error Handling

- API keys remain in `.env` and must not be committed.
- Credentials are read once when the application starts.
- Only HTTP and HTTPS are accepted.
- User URLs cannot contain credentials.
- Private and reserved network destinations are blocked before fetch and again before redirects.
- Missing `GEMINI_API_KEY` returns HTTP `503`.
- Invalid URLs and website validation failures return HTTP `422`.
- Gemini failures and inaccessible websites return HTTP `502`.
- Invalid Gemini structured output is rejected instead of returning generic placeholder analysis.
- Fetches require HTML or XHTML content.

## Running Tests

```powershell
py -m pytest -q
```

The tests cover URL validation, missing credentials, structured Gemini output, unparsed Gemini responses, API error handling, and private-address rejection.

## Limitations

- Competitor names must be confirmed through market research when not supported by the submitted page.
- Search volume and ranking claims are intentionally omitted.
- A website may block automated access or require JavaScript to render content.
- Dynamic or highly visual content may not be fully represented by the extracted text.
- The quality of competitor and market recommendations depends on source content and model reasoning.
