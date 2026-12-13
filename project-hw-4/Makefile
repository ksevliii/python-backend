PYTHON := .venv/bin/python
TESTS := .venv/bin/pytest -v ./test_controllers.py

.PHONY: venv install_requirements run test

venv:
	@python3 -m venv .venv

install_requirements:
	@$(PYTHON) -m pip install -r requirements.txt

run:
	@$(PYTHON) server.py

test:
	@${TESTS}