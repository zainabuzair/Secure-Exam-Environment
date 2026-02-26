🛡️ SecureProctor: Single-Page Exam Integrity System
A lightweight, vanilla HTML/CSS/JavaScript interface designed to monitor student behavior during digital examinations. It calculates a real-time Cheating Risk Score based on browser events and user activity.

🚀 Features
1. Behavior Tracking
The system monitors the following "suspicious" activities:

Tab Switching: Detects when the user minimizes the window or switches tabs.

Window Blur: Detects when the user clicks outside the browser window.

Idle Detection: Flags inactivity if no input is detected for 60 consecutive seconds.

Clipboard Protection: Monitors and penalizes "Copy" and "Paste" attempts.

Typing Bursts: Analyzes keystroke velocity to detect potential macro usage or automated text injection.

2. Dynamic Risk Scoring
Points are assigned based on the severity of the action:
| Action | Score |
| :--- | :--- |
| First Tab Switch | +5 |
| Second Tab Switch | +10 |
| Third+ Tab Switch | +20 |
| Paste Attempt | +25 |
| 60s Idle Time | +10 |
| Typing Burst | +15 |

Score Decay: To account for minor accidents, the score automatically decreases by 2 points every 30 seconds, provided no new violations occur.

3. Visual Feedback & Lockdown
Live Risk Levels: The UI updates from Safe (Green) → Warning (Yellow) → Suspicious (Orange) → High Risk (Red).

Visual Warning: A red "flash" overlay triggers on every penalty to act as a psychological deterrent.

Lockdown: Once the score hits 100, the exam is terminated, the input is disabled, and a lockout screen is displayed.

🛠️ Technical Architecture
The project follows a modular Model-View-Controller (MVC) inspired approach to keep the logic clean and maintainable.

Shutterstock

RiskEngine (Model): Manages the state, score calculations, and lockdown logic.

UI (View): Handles all DOM manipulations, animations, and the event log.

Tracker (Controller): Initializes event listeners and bridges user behavior to the Risk Engine.

📋 Installation & Usage
Download the index.html file.

Open the file in any modern web browser (Chrome, Firefox, Edge, or Safari).

Note: This is a standalone client-side application. No server or database is required for the demo.

⚠️ Important Disclaimer
This tool is designed for educational purposes and low-stakes environments. Because it runs entirely in the user's browser (client-side):

Tech-savvy users can bypass detection by disabling JavaScript or using browser developer tools.

For high-stakes exams, these logs should be synchronized with a backend database in real-time.

Browser "Paste" detection may vary based on security settings.

🔧 Future Roadmap
[ ] Server Integration: Send event logs to a REST API.

[ ] Snapshot Feature: Use the WebCam API to take periodic photos.

[ ] Grace Period: Add a 2-second delay for window blurs to prevent accidental penalties.