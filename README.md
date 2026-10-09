# Marketing Intelligence

AI-powered marketing optimization platform - Your Fractional CMO.

## Features

- **Campaign Analysis**: Multi-dimensional scoring with performance tracking
- **Channel Optimization**: ROAS analysis, budget allocation, channel mix optimization
- **Content Strategy**: Content performance by funnel stage, engagement tracking
- **Funnel Analytics**: Conversion optimization, leak identification
- **ROI Analysis**: CAC/CLV tracking, marketing spend efficiency
- **Industry Benchmarks**: KPI comparison against industry standards
- **AI Consultation**: Claude-powered CMO consultant

## Tech Stack

- **Backend**: Flask, SQLAlchemy, PostgreSQL
- **AI**: Anthropic Claude API
- **Frontend**: Bootstrap 5
- **Deployment**: Render

## Quick Start

```bash
pip install -r requirements.txt
export ANTHROPIC_API_KEY=<value of the shared secret, see "LLM API key" below>
python web/app.py
```

## LLM API key

The Anthropic API key is the shared secret `Demo-Apps-Share-API-Key` in Azure Key Vault `kv-demo-apps-shared` (subscription "Demo Apps"). Fetch it with:

```bash
az keyvault secret show --vault-name kv-demo-apps-shared --name Demo-Apps-Share-API-Key --subscription "Demo Apps" --query value -o tsv
```

Set the result as `ANTHROPIC_API_KEY` (in the Render dashboard for deployments). The AI client raises an error if the key is missing. The model defaults to `claude-sonnet-5-5` and can be overridden with `CLAUDE_MODEL`.

## AI Conversation Modes

- **General**: General marketing questions and guidance
- **Campaign Analysis**: Analyze campaign performance and optimize
- **Channel Optimization**: Optimize marketing channel mix and budget
- **Content Strategy**: Content marketing strategy and performance
- **Funnel Analysis**: Marketing funnel optimization
- **ROI Review**: Marketing ROI and spend efficiency
- **Benchmark Discussion**: Industry benchmarks and competitive analysis
- **Marketing Planning**: Strategic marketing planning and roadmaps

## Part of Fractional C-Suite

- **CFO**: Cash Flow Intelligence
- **CTO**: App Rationalization Pro
- **COO**: Operations Intelligence
- **CHRO**: Talent Intelligence
- **CMO**: Marketing Intelligence (this project)
- **CISO**: Security Intelligence
- **CEO**: Executive Intelligence

## License

Proprietary - Patriot Tech Systems Consulting LLC
