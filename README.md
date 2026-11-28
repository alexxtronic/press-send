# Press Send

The console for Press Send, a job-search service that finds senior roles, tailors each application
from a fact-checked record of the candidate, and stops at a prepared application the candidate sends.

`index.html` is a self-contained demo built from a fictional candidate and invented employers. It has
no server and makes no network calls. Open it in a browser.

What it shows:

- Overview: applications sent, response rate, how many reached an interview, weekly volume, and the
  supply of new roles per day.
- Applied: every application with its interest and history scores and what came back.
- Dream jobs: open roles ranked by interest match. Tick roles and submit them as the next batch.
- Copenhagen and Remote and U.S. East Coast: the same roles by place, with company type, size, and
  whether a remote role can be done from Europe.

The demo is rebuilt from the pipeline repository with `uv run python scripts/build_demo.py <path>`.
