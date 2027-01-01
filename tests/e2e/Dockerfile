FROM python:3.15-slim@sha256:0f67aa500f18586fe4e9bb124c4431661e28e5254fddab76027fc8b8fc751b8a AS e2etest

COPY ./tests/e2e/requirements-dev.txt /tests/e2e/requirements-dev.txt
RUN python -m pip install --upgrade pip
RUN pip install -r /tests/e2e/requirements-dev.txt

COPY ./tests/utils /tests/utils
COPY ./tests/e2e /tests/e2e

WORKDIR /tests
ENTRYPOINT ["python","-m", "pytest", "-s", "-rsx", "e2e"]
