## Installation

- Install `sphinx`:
    ```none
pip install sphinx
    ```

## Setup (once per installation)

- Until it's merged, get on drkitty's [docs](https://github.com/drkitty/cyder/tree/docs) branch.

- Run `sphinx-apidoc`:
    ```none
sphinx-apidoc -o docs cyder
    ```

## Viewing docs

- Make the html:
    ```none
cd docs
make html
    ```

- Run a web server at `docs/_build/html`:
    ```none
cd _build/html
python -m SimpleHTTPServer $port
    ```

- Go to localhost:8000 (or whatever port you chose) in your browser.