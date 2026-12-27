# Auto Job Engine (JD-Based Resume Selector + Auto-Applier)

## Quick Start (Windows PowerShell)
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
playwright install chromium
copy .env.example .env
```
1. Add your free Gemini API key to `.env`.
2. Copy your 6 resume PDFs into the `resumes/` folder using the exact filenames listed in `profile.json`:
   - `Koteswararao_Ediga_Resume_AI_FullStack.pdf`
   - `Koteswararao_Ediga_Resume_DA.pdf`
   - `Koteswararao_Ediga_Resume_DE.pdf`
   - `Koteswararao_Ediga_Resume_FastAPI.pdf`
   - `Koteswararao_Ediga_Resume_NodeJS_Express.pdf`
   - `Koteswararao_Ediga_Resume_SpringBoot.pdf`
3. Run once manually to log in to LinkedIn, Naukri, Indeed, and Glassdoor inside the persistent browser window (`./browser_profile/`):
   ```powershell
   python scraper.py
   python applier.py
   ```

   ## Continuous server mode
   `python applier.py` now runs continuously. It scrapes and processes NEW jobs every 30 minutes.
   To run one cycle only:

   ```powershell
   python applier.py --once
   ```

   Change the interval:

   ```powershell
   python applier.py --scrape-minutes 60
   ```
4. Launch the live tracker dashboard anytime:
   ```powershell
   streamlit run dashboard.py
   ```
5. Schedule daily automatic runs at 9:00 AM:
   ```powershell
   schtasks /create /tn "AutoJobEngine" /tr "%CD%\run_all.bat" /sc daily /st 09:00
   ```

## Sources and Safety
- Scraping sources: LinkedIn, Indeed, Glassdoor, Naukri, and Foundit.
- Matching resumes: profiles and PDF paths are configured in `profile.json`.
- Set `AUTO_APPLY=false` to stop before the final submit and review applications manually.
- Set `MIN_MATCH_SCORE` and `DAILY_APPLY_LIMIT` in `.env` to control matching and volume.
- Keep `.env` private. The file is ignored by Git and contains API and application configuration.
