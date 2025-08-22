Enhanced Clinic Ops Assistant
Overview
Enhanced Clinic Ops Assistant is an AI-powered clinic workflow management app built with Streamlit and leveraging AutoGen AgentChat for orchestrating multiple AI "agents." It is designed for outpatient clinics (OPDs) to streamline patient scheduling, medical intake, triage, clinical documentation, billing, and communication.

This app enables safe, efficient, and semi-automated clinic operations—improving patient experience and supporting administrative staff with minimal manual intervention.

Key Features
AutoGen Agent Orchestration: Runs a coordinated agent workflow (scheduling, intake, triage, scribe, billing, reminder).

Secure Configuration: Uses environment variables for model and API key management, with input validation.

Patient Appointment Scheduling: Accepts and validates appointments, with configurable time slots.

Medical Intake Automation: Structured JSON extraction from free-text symptom descriptions.

Clinical Documentation: Generates SOAP notes in markdown, ready for clinical use.

Triage Assessment: Assigns clinical urgency using a conservative protocol.

Automated Billing & Invoicing: Calculates fees, discounts, and taxes; generates an invoice object.

Professional PDF Report Generation: Exports detailed visit summaries as downloadable PDFs with professional formatting.

Database Storage: Persists visits and appointments in a local SQLite database.

Configurable UI: User-friendly interface with toggles for saving data, exporting PDFs, and debugging agent responses.

Quick Start
1. Requirements
Python 3.9+

Streamlit (pip install streamlit)

AutoGen AgentChat API (pip install autogen-agentchat autogen-ext)

ReportLab (pip install reportlab)

python-dotenv (pip install python-dotenv)

2. Set Environment Variables
Create a .env file in your project folder with the following entries:

text
OPENAI_API_KEY=sk-your-openai-api-key
DEFAULT_MODEL=gpt-4o-mini
FUTURE_ACCEPT_DAYS=7             # optional, default 7
CLINIC_OPEN_HOUR=8               # optional, default 8 (8:00 AM)
CLINIC_CLOSE_HOUR=20             # optional, default 20 (8:00 PM)
DB_PATH=clinic_ops_enhanced.db   # optional, default
3. Run the App
text
pip install streamlit autogen-agentchat autogen-ext python-dotenv reportlab
streamlit run clinic_enhanced.py
Access the web interface at the indicated local URL from Streamlit.

How It Works
User enters patient info, appointment preference, and symptoms via the UI.

The app validates all inputs (e.g., phone, time window, required fields).

On submission, agents are initialized:

SchedulerAgent: Schedules appointment if criteria are met

IntakeAgent: Structures free-text symptoms/history into JSON

TriageAgent: Assigns urgency and red flags

ScribeAgent: Generates markdown SOAP note

BillingAgent: Calculates invoice and fees

ReminderAgent: Drafts SMS/email reminder

Results are displayed in tabs:

Appointment & triage

Clinical notes & intake summary

Billing/invoice

Communication template

Options to save to a database and/or export a visit PDF report.

Database
The app creates a SQLite database (by default clinic_ops_enhanced.db) with tables and indexes for storing visits and appointments.

Customization
Doctors, departments, visit types, and billing rates are all configured at the top of the app script for easy editing.

Booking window and clinic hours are set via .env variables.

PDF generation uses ReportLab for advanced formatting (adjust header/footer, styles, etc.).

Security & Limitations
Never use in place of licensed medical professionals. This tool is for workflow support only.

No sensitive data is sent externally other than to OpenAI API (for agent processing).

Always handle API keys securely.

This assistant does not provide clinical advice, triage, or diagnostics on its own. Always have a human review agent outputs.

Troubleshooting
Module import errors: Ensure all dependencies are installed with correct versions.

Missing/OpenAI API errors: Set your OPENAI_API_KEY and other required .env variables.

Database issues: The UI displays DB status in the sidebar; check file permissions for database creation.

Agent errors, invalid JSON, or unexpected UI behavior will show friendly error messages and debug tips in the sidebar.

Acknowledgments
Built using Streamlit, AutoGen AgentChat, and OpenAI models.

PDF formatting powered by ReportLab.

Inspired by best practices in digital health workflow and security.

License
This project is for demonstration and educational purposes. Adapt for your environment following all local regulations.

Disclaimer
This system does not constitute or replace medical advice, diagnosis, or treatment. In case of emergencies, contact local health services immediately. Use responsibly.

