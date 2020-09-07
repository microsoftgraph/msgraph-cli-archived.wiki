## Prerequisites
* [Python](https://www.python.org/downloads/)
* [Pip](https://pypi.org/project/pip/)
* [Pipenv](https://pypi.org/project/pipenv/)


## Setting up
1. Clone this Github repository `https://github.com/microsoftgraph/msgraph-cli.git`
2. `cd` into the cloned repo and and run `pipenv shell` to activate a virtual environment
3. Install dependencies with `pipenv install --skip-lock`
4. `cd` into `build_scripts/` and run `python install_extensions.py`
5. Use the CLI by running `./mg -h`
