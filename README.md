# Shot Tracker

A simple web app built with *Python** and *Streamlit* to track match shots, visualize goal placements live, and export CSV logs for the Safaricom Chapa Dimba tournament.

# Features
* *Two-Team Tracking:* Log shots for both *Own Team* and *Opponent* in the same match.
* *Live Goal Map:* Plots goals (green) and misses (red) with jersey numbers automatically labeled.
* *Team Filter:* Switch between viewing *All Teams*, *Own team*, or *Opponent*.
* *Export & Reset:* Download the match log as a CSV or clear the table to start a new game.

# How to Use
1. Open the app link in your browser.
2. In the sidebar, pick the *Team*, enter the *Player Name* and *Jersey Number*, and adjust the *X* and *Y* sliders.
3. Click *Save Shot* to log it on the map and table.
4. Click *Download Complete Match Data CSV* when you're done, or *Clear Data / Start Fresh* for the next match.

# How to Run Locally
```bash
pip install -r requirements.txt
streamlit run app.py
