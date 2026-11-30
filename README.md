FixFlow

AI maintenance request triage for student housing. MIST 5400, Fall 2026, Track 2: Product. Group 5: Mason, Katie, Brian and Tim.

Live app: https://fixflow-uga.streamlit.app

Residents describe a maintenance problem in their own words. FixFlow asks up to three targeted follow-up questions, and the property manager receives a complete work order with the urgency, the right trade to dispatch and a response window. We built it as the operations team at Classic City Student Living, a fictional student housing company.

Try it (2 minutes)
Open the live app. If nobody has used it for a while, it can take up to a minute to wake up.
On Resident portal, type a problem (for example "something smells weird") or tap one of the examples.
Answer FixFlow's follow-up question. You'll get a receipt with a work order number and the expected response time.
Open Manager dashboard in the sidebar. The new work order is in the queue, sorted by urgency. You can expand it to see the AI's reasoning, change the AI's call, or update the status.
Back on Resident portal, the My requests tab shows the status update.

The System view panel shows the structured data the AI returns on each turn. Reset demo data in the sidebar restores the sample work orders. If a reply gets stuck, refresh the page.

How it works
Resident describes the problem in plain words, with an optional photo.
Safety check (our code): a keyword scan for gas, fire, sparking, CO alarms and flooding shows safety steps right away and forces Emergency.
AI asks and classifies (Gemini): asks up to 3 questions, then returns a structured work order (category, urgency, location, summary).
Company rules decide (our code): the category picks the trade and the urgency picks the response window (Emergency within 2 hours, Urgent within 24 hours, Routine within 3 to 5 business days).
Manager dispatches: the dashboard shows every order sorted by urgency, with the full conversation attached. Managers can override the AI, and the AI's original call is kept.

FixFlow does not contact anyone on its own. The manager makes the dispatch decision.

Files
File	What it does
app.py	The Streamlit app: Resident portal, Manager dashboard and How it works pages
fixflow_core.py	Gemini agent and system prompt, safety check, company rules, work order storage
sample_orders.py	Sample work orders that fill the dashboard for the demo
evaluate.py	Runs the 20 test scenarios through the real AI and scores the results
test_cases.json	The 20 scenarios and their correct answers
requirements.txt	Python packages
.streamlit/config.toml	App theme
.streamlit/secrets.toml.example	Template for the Gemini API key

Work orders are saved to a work_orders.json file on the server. That's enough for a prototype; a real deployment would use a database connected to the company's work order system.

Run it locally

You need Python 3.10 or newer and a free Gemini API key from aistudio.google.com.

pip install -r requirements.txt

Copy .streamlit/secrets.toml.example to .streamlit/secrets.toml and add your key:

GEMINI_API_KEY = "your-key"

Then start the app:

streamlit run app.py

The sidebar should say Connected to Gemini. If it says Offline test mode, the key wasn't found, and keyword rules are standing in for the AI. Offline mode is for testing the screens only.

Run the evaluation
export GEMINI_API_KEY="your-key"      # Windows: set GEMINI_API_KEY=your-key
python evaluate.py                     # all 20 scenarios
python evaluate.py --limit 5           # quick check

Each scenario runs as a full conversation, with a second Gemini call playing the resident using only the facts in test_cases.json. Results are saved to eval_results.csv (one row per scenario) and eval_summary.md (metrics table). A full run takes about 5 to 10 minutes because of free-tier rate limits.

Our results (20 scenarios): 6 of 6 emergencies caught, right trade 18 of 20, right urgency 17 of 20, 1 false emergency out of 14 non-emergencies, and 0.6 follow-up questions per request on average. The product write-up covers the full evaluation and what we changed.

Limitations
A prototype with made-up residents: no login, and work order storage resets when the server restarts.
Uses Gemini's free tier, so replies can slow down when Google's servers are busy.
Tested on 20 scenarios plus classmates during the live demo, so the accuracy numbers are a small sample.
