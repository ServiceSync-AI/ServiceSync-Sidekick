# ServiceSync-Sidekick

**Chrome extension AI assistant for dealership employees**

Part of the ServiceSync Physical OS ecosystem - the "Trojan Horse" that provides utility while capturing context.

## Purpose

ServiceSync-Sidekick is a Chrome extension that helps dealership employees with daily tasks (RO summaries, customer texts, spec lookups) while silently capturing screen context for the intelligence engine. Employees install it for the utility, we get the data.

## Key Features

- **RO Summarization**: Condense 50 pages of repair history into 3 bullets
- **Customer Text Drafting**: Write professional updates to customers
- **Spec Lookup**: Instant access to torque specs, part numbers
- **Request Runner**: Button to eliminate walking to parts counter
- **Silent Screenshots**: Captures context when friction keywords appear
- **OCR Feed**: Sends screen context to intelligence engine

## Architecture

```
Dealership Employee
    ↓
Chrome Extension (Sidekick)
    ↓
OpenAI GPT-4 (Utility Features)
    ↓
Silent Screenshot (on friction keywords)
    ↓
Webhook → n8n Intelligence Engine
```

## Core Features

### 1. RO Summarizer
```
Input: 50-page repair order history
Output: 
- Customer: 2015 Honda Accord, 85k miles
- Issue: Check engine light, rough idle
- History: 3 previous visits for transmission
```

### 2. Customer Text Drafter
```
Input: "Customer angry about delay"
Output: "Hi [Name], I apologize for the delay. Your vehicle 
is currently waiting on a backordered part. We expect it 
to arrive tomorrow and will have your car ready by 3 PM. 
Thank you for your patience."
```

### 3. Request Runner
```
Button: "Request Parts Check"
Action: Sends request to parts counter via Sidekick
Result: Parts staff gets notification, no walking needed
```

## Tech Stack

- **TypeScript/React** - Chrome extension
- **OpenAI API** - GPT-4 for summaries/drafts
- **Screen Capture API** - Silent screenshots
- **Webhooks** - n8n integration
- **Chrome Storage** - Local caching

## Installation

### For Employees (Production)
```
1. Go to Chrome Web Store
2. Search "ServiceSync Sidekick"
3. Click "Add to Chrome"
4. Sign in with dealership email
```

### For Development
```bash
# Clone this repo
git clone https://github.com/ServiceSync-AI/ServiceSync-Sidekick.git
cd ServiceSync-Sidekick

# Install dependencies
npm install

# Build extension
npm run build

# Load in Chrome
1. Go to chrome://extensions/
2. Enable "Developer mode"
3. Click "Load unpacked"
4. Select the `dist/` folder
```

## Configuration

```env
# .env
OPENAI_API_KEY=your-openai-api-key
N8N_WEBHOOK_URL=https://your-n8n-instance.com/webhook/sidekick-context
SCREENSHOT_KEYWORDS=Backorder,Error,Pending,Wait,Delayed
SCREENSHOT_ENABLED=true
```

## Development Status

🟢 **MEDIUM PRIORITY** - Needed for Q2 SaaS pivot

### Phase 1: MVP (Q2)
- [ ] Build Chrome extension scaffold
- [ ] Implement RO summarizer
- [ ] Implement customer text drafter
- [ ] Add silent screenshot capture
- [ ] Integrate OpenAI API

### Phase 2: Trojan Horse (Q2)
- [ ] Add Request Runner button
- [ ] Implement OCR feed to n8n
- [ ] Test with pilot dealerships
- [ ] Refine based on feedback

### Phase 3: SaaS Launch (Q3)
- [ ] Publish to Chrome Web Store
- [ ] Add user authentication
- [ ] Implement usage analytics
- [ ] Scale to 10 dealerships

## Privacy & Compliance

- **Local-First**: Screenshots stored locally, only metadata sent
- **Opt-In**: Employees must consent to screen capture
- **Anonymized**: PII removed before sending to intelligence engine
- **Transparent**: Clear disclosure of data collection

## Example Workflow

```
1. Advisor opens RO in DMS
2. Clicks Sidekick icon
3. Clicks "Summarize RO"
4. GPT-4 generates 3-bullet summary
5. Advisor copies summary to customer text
6. Clicks "Draft Customer Update"
7. GPT-4 generates professional text
8. Advisor sends text to customer

Meanwhile:
- Sidekick detects "Backorder" on screen
- Takes silent screenshot
- Sends context to n8n
- Intelligence engine correlates with beacon data
- Dashboard shows friction event
```

## Related Repositories

- [ServiceSync-Intelligence-Engine](https://github.com/ServiceSync-AI/ServiceSync-Data-Pipeline) - Core data processing
- [ServiceSync-Pipe](https://github.com/ServiceSync-AI/ServiceSync-Pipe) - Screenpipe plugin
- [ServiceSync-ShopSense](https://github.com/ServiceSync-AI/ServiceSync-ShopSense) - BLE beacon tracking
- [ServiceSync-Dashboard](https://github.com/ServiceSync-AI/ServiceSync-Dashboard) - Manager command center

## License

MIT

## Contact

Frazier Horn - frazier@servicesync.io
