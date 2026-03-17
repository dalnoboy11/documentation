---
title: Backend
description: "Backend development"
---

## Finding the backend repository

The backend repository is hosted @ https://github.com/hacs/integration

## Target branch for contributor PRs

When contributing to the backend, target your PR against the `main` branch.


## Creating your code changes using the devcontainer

1. Spin up the [devcontainer](/docs/contribute/devcontainer.md).

2. Add your code changes.
3. To start a preview of the application, issue the following command:

    ```bash
    scripts/develop
    ```

    - You have now started a local instance of Home Assistant with HACS on `http://localhost:8123`


    - To use and see HACS inside the local Home Assistant instance, you need to [configure it in the Home Assistant UI](/docs/use/configuration/basic.md)

4. When you are happy with the result, push the changes to your fork and create a PR to have it merged to the HACS base.

## Testing locally

Before submitting your PR, make sure to run the tests locally inside the devcontainer:

1. To run the full test suite, use:

    ```bash
    scripts/test
    ```

2. To run a specific test file, use:

    ```bash
    python -m pytest tests/path/to/test_file.py -xvs
    ```

3. To run linting and formatting checks, use:

    ```bash
    scripts/lint
    ```

Make sure all tests pass and there are no linting errors before pushing your changes.