# Find Evil Agent

An autonomous cybersecurity incident response agent that analyzes system logs, detects threats, and generates structured investigative narratives.

## Features
- Autonomous Log Analysis — Detects suspicious activities with exact line number tracking
- Self-Correction — Agent validates its own findings and retries if errors detected
- Accuracy Validation — Every finding is traceable to specific log entries
- Structured Reports — Generates professional incident response narratives
- JSON Report Export — Saves full analysis to report.json

## Requirements
- Python 3.12+
- Ubuntu (WSL2 or native)
- Groq API Key (free at console.groq.com)

## Setup
1. Clone this repository
git clone https://github.com/ciputrii21/find-evil-agent.git
cd find-evil-agent

2. Create virtual environment
python3 -m venv venv
source venv/bin/activate

3. Install dependencies
pip install groq python-dotenv

4. Create .env file and add your Groq API key
GROQ_API_KEY=your_api_key_here

5. Run the agent
python3 agent.py

## How It Works
1. Log Ingestion — Agent reads system log text
2. Threat Detection — Scans for suspicious keywords with line tracking
3. AI Analysis — Groq LLM generates investigative narrative
4. Validation — Agent validates AI output against actual findings
5. Self-Correction — If validation fails, agent retries automatically
6. Report Export — Full report saved to report.json

## Architecture
Log Input -> analyze_log() -> Groq LLM -> validate_findings() -> Self-correction loop -> report.json

## Hackathon
Built for FIND EVIL! Hackathon by SANS Institute
Theme: AI threats strike in minutes. Build the defender that responds in seconds.

## License
MIT
