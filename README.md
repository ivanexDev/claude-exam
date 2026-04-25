# Claude Certified Architect – Exam Simulator

Practice simulator for the **Claude Certified Architect – Foundations** certification.  
60 questions · 120 minutes · Passing score: 720/1000

## How to start

```bash
cd ~/Desktop/exam-simulator && python3 -m http.server 8080
```

Then open in your browser:

```
http://localhost:8080
```

## Project structure

```
exam-simulator/
├── index.html       # Simulator (UI + logic)
├── questions.json   # Question bank (60 questions)
├── styles.css       # Styles
└── README.md
```

## Features

- 60 questions covering all 5 official exam domains
- 120-minute countdown timer with visual alerts
- Question map showing answered / flagged / unanswered status
- Scaled score 100–1000 with PASS / FAIL indicator
- Performance breakdown by domain
- Full question review with explanations after submission

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| `←` / `→` | Previous / next question |
| `1` `2` `3` `4` | Select answer option |
| `F` | Flag / unflag for review |
