# Complete Step-by-Step GitHub Upload Guide
## Financial News Analysis & Stock Price Prediction

---

## PHASE 1 — Set up the project files on your machine
### (Do this in File Explorer / Windows)

**Step 1.1 — Copy the 3 new files into your project folder**

Copy these 3 files into:
`C:\Users\SK Traders\Desktop\Financial News Analysis and stock price prediction\`

Files to copy:
- `README.md`
- `requirements.txt`
- `LICENSE`
- `.gitignore`   ← this file starts with a dot, make sure it copies correctly

Your folder should now look like:
```
Financial News Analysis and stock price prediction\
    .gitignore
    LICENSE
    README.md
    requirements.txt
    CANDIDATES EVALUATION TASK.pdf   (will be ignored by git)
    Financial News Analysis and Stock Price prediction.ipynb
    reuters_headlines.csv
    sp500_companies.csv
    outputs\
        task1\
        task2\
        task3\
        task4\
        task5\
```

---

## PHASE 2 — Create the GitHub Repository
### (Do this in your browser)

**Step 2.1 — Go to GitHub**
Open: https://github.com/new

**Step 2.2 — Fill in the form EXACTLY like this:**

| Field | Value |
|---|---|
| Repository name | `financial-news-stock-prediction` |
| Description | `End-to-end analysis of 32,715 Reuters financial news articles: NLP ticker extraction, stock price forecasting (ARIMA, Prophet, MLP), and news sentiment impact evaluation.` |
| Visibility | **Public** ← important for recruiters |
| Initialize repository | **LEAVE UNCHECKED** (we will push from local) |
| Add .gitignore | **None** (we already have one) |
| Add a license | **None** (we already have one) |

**Step 2.3 — Click "Create repository"**

You will see an empty repo page. Keep this tab open — you'll need the URL.
The URL will be: `https://github.com/Shahbaz-Ahmed999/financial-news-stock-prediction`

---

## PHASE 3 — Initialize Git and Upload
### (Run these commands in Command Prompt one by one)

**Step 3.1 — Open Command Prompt**
Press `Win + R`, type `cmd`, press Enter

**Step 3.2 — Navigate to your project folder**
```cmd
cd "C:\Users\SK Traders\Desktop\Financial News Analysis and stock price prediction"
```

Verify you are in the right folder:
```cmd
dir
```
You should see: `.gitignore`, `README.md`, `requirements.txt`, etc.

---

**Step 3.3 — Configure your Git identity (only needed once)**
```cmd
git config --global user.name "Shahbaz Ahmed"
git config --global user.email "your-email@example.com"
```
Replace `your-email@example.com` with the email you used to sign up to GitHub.

---

**Step 3.4 — Initialize the local Git repository**
```cmd
git init
```
Expected output: `Initialized empty Git repository in ...`

---

**Step 3.5 — Connect to your GitHub repository**
```cmd
git remote add origin https://github.com/Shahbaz-Ahmed999/financial-news-stock-prediction.git
```

Verify the connection:
```cmd
git remote -v
```
Expected output:
```
origin  https://github.com/Shahbaz-Ahmed999/financial-news-stock-prediction.git (fetch)
origin  https://github.com/Shahbaz-Ahmed999/financial-news-stock-prediction.git (push)
```

---

**Step 3.6 — Stage all files (respecting .gitignore)**
```cmd
git add .
```

Check what will be committed (optional but recommended):
```cmd
git status
```
You should NOT see:
- `CANDIDATES EVALUATION TASK.pdf`
- `outputs/task1/reuters_cleaned.csv`
- `outputs/task3/ohlcv/`
- `outputs/task3/task3_retrieval.log`
- `outputs/task5/articles_with_sentiment.csv`

---

**Step 3.7 — Create your first commit**
```cmd
git commit -m "Initial commit: Financial News Analysis & Stock Price Prediction

- Task 1: EDA on 32,715 Reuters financial articles (2018-2020)
- Task 2: NLP ticker extraction using spaCy + fuzzy matching (306 tickers)
- Task 3: Financial data retrieval via yfinance (277 tickers, 2017-2020)
- Task 4: 30-day price forecasting with ARIMA, Prophet, MLP Ensemble
- Task 5: VADER sentiment analysis and news-price impact evaluation"
```

---

**Step 3.8 — Set branch name to main**
```cmd
git branch -M main
```

---

**Step 3.9 — Push to GitHub**
```cmd
git push -u origin main
```

You will be prompted for credentials:
- Username: `Shahbaz-Ahmed999`
- Password: use a **Personal Access Token** (NOT your GitHub password)

### How to create a Personal Access Token (PAT):
1. Go to: https://github.com/settings/tokens
2. Click "Generate new token (classic)"
3. Note: `financial-news-project`
4. Expiration: 90 days
5. Tick: `repo` (full repository access)
6. Click "Generate token"
7. COPY THE TOKEN immediately — it only shows once
8. Paste it as your password in the git push prompt

---

**Step 3.10 — Verify the upload**

Go to: https://github.com/Shahbaz-Ahmed999/financial-news-stock-prediction

You should see:
- ✅ README.md renders with badges and formatted sections
- ✅ All output figures visible in the outputs/ folders
- ✅ The notebook (.ipynb) is viewable directly on GitHub
- ✅ CANDIDATES EVALUATION TASK.pdf is NOT present

---

## PHASE 4 — Final Polish (Do these in the browser)

**Step 4.1 — Add repository topics (tags)**
1. On your repo page, click the gear icon ⚙️ next to "About"
2. Add these topics (makes your repo discoverable):
   ```
   python  financial-analysis  nlp  stock-prediction  time-series
   machine-learning  sentiment-analysis  reuters  pandas  jupyter-notebook
   ```
3. Add website if you have portfolio: leave blank otherwise
4. Click "Save changes"

**Step 4.2 — Add a repository description**
Same gear icon → Description:
```
End-to-end financial NLP pipeline: 32k Reuters articles → ticker extraction → price forecasting (ARIMA, Prophet, MLP) → sentiment impact analysis
```

**Step 4.3 — Pin the repository to your profile**
1. Go to your profile: https://github.com/Shahbaz-Ahmed999
2. Click "Customize your pins"
3. Select `financial-news-stock-prediction`
4. Click "Save pins"

---

## PHASE 5 — What to Write on Your CV

In your CV under Projects:

```
Financial News Analysis & Stock Price Prediction  |  Python · NLP · ML  |  2025
github.com/Shahbaz-Ahmed999/financial-news-stock-prediction

• Analysed 32,715 Reuters financial news articles (2018–2020) using VADER
  sentiment analysis and spaCy NER to extract 306 stock tickers
• Built a three-model forecasting pipeline (ARIMA, Facebook Prophet, MLP
  Neural Network) achieving 8–19% MAPE on 30-day price forecasts
• Conducted event study and Pearson/Spearman correlation analysis linking
  news sentiment to stock price movements (BA: r=0.074, p=0.009)
• Identified COVID-19 market shock via corpus-level sentiment dip (March
  2020 compound score = −0.104, lowest in the dataset)
```

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `git` is not recognized | Install Git from https://git-scm.com/download/win |
| Authentication failed | Use a Personal Access Token, not your password |
| Large file rejected | Check .gitignore is working; run `git status` to see what's staged |
| Push rejected (non-fast-forward) | Run `git pull origin main --rebase` then push again |
| `.gitignore` not working | Run `git rm -r --cached .` then `git add .` to reset tracking |

---

## Quick Reference — Git Commands

```cmd
# Check current status
git status

# See commit history
git log --oneline

# Make a change and update GitHub
git add .
git commit -m "Update: description of change"
git push
```
