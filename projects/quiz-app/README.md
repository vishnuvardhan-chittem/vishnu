# QuizTime

This Flask app is a local demo. Start it before using the **Open quiz app** button in the portfolio.

## Run on Windows

From the portfolio folder, open a VS Code terminal and run:

```powershell
cd .\projects\quiz-app
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

Then open <http://127.0.0.1:5000> in your browser, or click **Open quiz app** on the portfolio. Create an account from the login page to get started.

Keep the terminal running while you use the app. Press `Ctrl+C` there to stop it.

This demo stores accounts and scores locally in JSON files. It is intended for local testing, not public deployment.
