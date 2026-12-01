# devops-10-ci-app

Учебное Flask-приложение для практической работы № 10.

CI: Pylint → pytest → Docker build → smoke-test → GHCR.

Публикация образа выполняется только из main.

- Health endpoint: /health
- Образ: ghcr.io/zenonra/devops-10-ci-app
- Workflow: .github/workflows/ci.yml