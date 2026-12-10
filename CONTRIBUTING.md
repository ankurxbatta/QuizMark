# Contributing to QuizMark

Thanks for your interest in QuizMark! 🎓

QuizMark started as my capstone project: an instructor tool that ingests PDF
textbooks (600+ pages), generates exam questions (MCQ, short answer,
true/false) using DeepSearch RAG, and auto-marks student answers with AI
feedback checked against the source textbook. It graded a real quiz for
~150 students and agreed with the instructor at r = 0.80.

It's now open source under the MIT License, and contributions of all kinds
are genuinely welcome — whether you're a developer, a teacher who tried it
with a real textbook, or someone who just has an idea.

## Ways to contribute

- **Code** — fix a bug, improve a feature, or pick up an issue labelled
  `good first issue` or `help wanted`.
- **Testing with real textbooks** — run QuizMark on a textbook from your
  subject area and report what worked and what didn't: question quality,
  marking accuracy, ingestion problems, confusing UI. Real-world feedback
  from instructors is just as valuable as code.
- **Feedback and ideas** — open an issue describing what you wish QuizMark
  did, or how it could fit your classroom workflow.
- **Documentation** — clearer setup instructions, screenshots, a
  troubleshooting FAQ, or fixes to typos and unclear steps. If you got
  stuck during setup, documenting how you got unstuck helps the next person.

Not sure where to start? Open an issue and say hello — happy to point you
at something that fits.

## Setting up QuizMark

QuizMark is **self-hosted** — there is no hosted website to sign up for.
You run it on your own machine or server, so your textbooks and student
data stay with you.

You need:

- **Docker Desktop**
- A **Gemini API key** (free quota)
- An **OpenAI API key** (paid)
- An **Anthropic API key** (paid)

Then:

```bash
# Mac / Linux
bash setup.sh

# Windows
setup.bat
```

The script auto-generates `SECRET_KEY`, prompts for your three API keys
and an admin password, builds the Docker images, and starts all services.
Open <http://localhost:3000> and log in with `admin` plus the password you
chose.

Typical cost to fully ingest a 600-page textbook is ~$0.22, mostly
vision/chart descriptions.

Known limitations to be aware of:

- Scanned / image-only PDFs are not supported — the PDF needs a text layer.
- All three API keys (Gemini, OpenAI, Anthropic) are required for full
  functionality; the system falls back between providers when one hits its
  quota.

Useful commands once it's running:

```bash
docker compose down        # stop everything
docker compose up -d       # restart without rebuilding
docker compose logs -f     # follow logs
```

See the README for the full architecture (8 specialised Celery workers),
API key setup, and configuration docs in `docs/`.

## Development workflow

### Backend (Python 3.11)

```bash
cd backend
python3.11 -m venv .venv-test
.venv-test/bin/pip install -r requirements.txt -r requirements-dev.txt
.venv-test/bin/pytest tests -q   # no DB or network needed
.venv-test/bin/ruff check app tests
```

Please make sure tests pass and `ruff` is clean before opening a PR.
CI (GitHub Actions) runs lint + tests + builds on every push to `main` /
`Develop` and on PRs.

### Frontend (Next.js / TypeScript)

```bash
cd frontend
npm install
npm run dev     # local dev server
npm run build   # production build (also run by CI)
```

## Pull requests

1. Fork the repo and create a branch for your change.
2. Keep the change focused — one fix or feature per PR is easier to review.
3. Run the backend tests/lint and/or frontend build, as relevant.
4. Describe **what** you changed and **why** in the PR description. If it
   fixes an issue, reference it (e.g. `Fixes #12`).
5. Screenshots are very welcome for UI changes.

Small PRs are great. If you're planning something large, please open an
issue first so we can talk it through before you invest a lot of time.

## Reporting issues

When reporting a bug, please include:

- What you were trying to do, and what happened instead
- Steps to reproduce, if you can
- Your setup: OS, Docker version, and whether setup completed cleanly
- Relevant log output (`docker compose logs`) — **never paste your API
  keys or passwords**
- For ingestion/marking problems: the kind of PDF involved (page count,
  subject, whether it has a text layer) — please don't upload copyrighted
  textbooks

Feature requests and classroom feedback are welcome as issues too. Tell us
about your teaching context — it helps prioritize.

## Code of conduct

Be kind. QuizMark is a small, friendly project that started as a student
capstone, and many contributors will be first-time open-source
contributors, teachers, or students.

- Be respectful and constructive in issues, PRs, and reviews.
- Assume good intent; ask questions before criticizing.
- No harassment, discrimination, or personal attacks of any kind.
- Feedback on code and ideas is welcome; feedback on people is not.

If something makes you uncomfortable, reach out to the maintainer and it
will be taken seriously.

## License

By contributing, you agree that your contributions will be licensed under
the project's [MIT License](LICENSE).

---

Thanks again for helping make QuizMark better for instructors and
students everywhere. 💙
