# Attendless NIBM

Works out your attendance from the NIBM timetable, and how many classes you can still miss while staying above 80%.

> [!WARNING]
> **Old student project, no longer updated.**
> - The timetable links are from 2025 and may have stopped working.
> - Check your real attendance with NIBM before relying on these numbers.

For a timetable that stays up to date in your calendar, see [NIBM Calendar Sync](https://github.com/dilukshann7/nibm-schedule-sync).

## Run it locally

You need Python 3.

```bash
pip install -r requirements.txt
streamlit run attendlessnibm.py
```

Load a timetable, match its session names to modules, then enter the classes you missed.

Built with Python, Streamlit and pandas. This is not an official NIBM tool.
