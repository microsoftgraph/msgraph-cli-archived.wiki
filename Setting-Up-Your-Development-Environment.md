## Prerequisites
* [Python](https://www.python.org/downloads/)
* [Pip](https://pypi.org/project/pip/)
* [Virtualenv](https://pypi.org/project/virtualenv/)
* Curl
* Unzip. `choco install unzip`

## Setting up
1. Clone this Github repository `https://github.com/microsoftgraph/msgraph-cli.git`
2. `cd` into the clone repo and create a virtual environment with the command `virtualenv venv`
3. Activate the virtual environment by `cd`ing into venv/script and running `activate` in **cmd** or `./activate` in **powershell**.
4. `cd` to the root of your project
5. Then `cd` to `src/msgraph-cli`, `src/msgraph-cli-core` and `src/msgraph-core` and run `pip install -r requirements.txt` to install dependencies and `python setup.py sdist bdist_wheel` to build them.
