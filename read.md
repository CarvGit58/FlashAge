FlashAge

IMPORTANT: All secrets are redacted in this repo. Replace placeholders in .env.example with real credentials on your local machine or server, and never commit .env with real keys.

Files:
- conversation.json         # Redacted conversation (replace with your content)
- .env.example              # Placeholder secrets
- orchestrator.py           # Orchestrator placeholder
- attachments/agents/       # Agent placeholders
- docker-compose.yml
- commands.txt
- metadata.json
- manifest.json

Quick local usage (UserLAnd):
1) Edit conversation.json (nano conversation.json) and copy .env.example -> .env (locally)
2) Create virtualenv and run (example):
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt || true
3) Archive for transfer:
   tar -czf flashloan_agent_export_$(date +%F).tar.gz conversation.json read.md metadata.json attachments
   sha256sum flashloan_agent_export_$(date +%F).tar.gz > flashloan_agent_export.sha256
