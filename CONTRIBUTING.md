# Contributing to Docshift

Thanks for your interest in improving Docshift! For larger changes, open an issue first so we can agree on the approach. Small bug fixes and documentation improvements are welcome as pull requests.

## Set up the project

Follow the local setup instructions in [README.md](README.md). The backend tests use `pytest` and the dependencies in `backend/requirements-dev.txt`. Word-to-PDF and compression tests are skipped when LibreOffice or Ghostscript is unavailable.

## Make and verify your change

1. Fork the repository and create a branch for your change.
2. Keep the change focused and update the README if behavior or setup instructions change.
3. Run the tests from `backend/` with `python -m pytest`.
4. Open a pull request describing the problem, your changes, and the test results. Include screenshots for visible frontend changes.

Please do not include uploaded documents, generated artifacts, or secrets in commits.
