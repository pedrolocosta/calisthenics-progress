# Calisthenics Progress

A mobile-first, installable Progressive Web App for calisthenics training and a future longitudinal Data Science portfolio project.

## Features
- Workout A — muscle-up: explosive pulls, assisted transitions, Bulgarian split squats.
- Workout B — handstand: wall handstands, pike push-ups, assisted pistol squats.
- Workout C — strength: straight-bar dips, tempo push-ups, single-leg glute bridges.
- Per-set logging, completion tracking, technique notes and Sunday run checklist.
- Four strength and skill assessment metrics, progress charts, eight-week targets and history.
- Local JSON export and restore, offline support, iPhone Home Screen installation.

## Baseline
| Metric | Initial baseline | Initial target |
|---|---:|---:|
| Strict pull-ups | 7 | 12 |
| Dips | 11 | 15 |
| Push-ups | 15 | 25 |
| Wall handstand (seconds) | 20 | 45 |

The baseline is a seed assessment, not a logged workout. Goals are provisional and progression depends on technique, comfort and recovery rather than hard deadlines.

## Run and deploy
To test locally, run `python -m http.server 8000` from the repository root and visit `http://localhost:8000`.

To deploy on Cloudflare Pages: in the Cloudflare dashboard choose **Workers & Pages → Create → Pages → Connect to Git**, select `pedrolocosta/calisthenics-progress` and branch `main`, set **Framework preset: None**, leave **Build command** blank, and use the repository root (`/`) as the output directory. After deployment, open the HTTPS website in iPhone Safari → Share → Add to Home Screen.

## Privacy and limitations
The application stores data in browser `localStorage`. It does not sync across devices. Clearing website/app data may delete records; export backups regularly. Do not commit workout backups or sensitive health data to this public repository. This is a personal training tracker, not medical guidance.

## Data Science roadmap
1. **Instrumentation:** stable exercise/session IDs, precise workout timestamps, variants, assisted effort, reps, hold durations, RPE and validation.
2. **Data engineering:** opt-in anonymized exports; Pandas preprocessing and reusable schema checks; missing values and deduplication.
3. **Exploratory analysis:** frequency, workout volume, adherence, strength trends and learning curves using Pandas, NumPy and Matplotlib.
4. **Statistics:** describe variability and uncertainty; compare phases carefully without inferring causation from an observational personal dataset.
5. **Optional ML:** once there are enough reliable sessions, compare time-aware baseline forecasts to simple models and avoid temporal leakage.
6. **Portfolio:** notebooks, data dictionary, reproducible environment, unit tests, and synthetic sample data for public demonstration.

### Prospective schema
`session_id`, `performed_at`, `exercise_id`, `variation`, `set_number`, `reps`, `hold_seconds`, `perceived_effort`, `session_notes`.

**Principle:** collect actual data first. Do not imply predictive accuracy before it has been evaluated.
