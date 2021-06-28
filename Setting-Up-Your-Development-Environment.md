## Prerequisites
* [Python](https://www.python.org/downloads/)
* [Pip](https://pypi.org/project/pip/)
* [Pipenv](https://pypi.org/project/pipenv/)
* [autorest](https://github.com/Azure/autorest)


## Setting up
1. Clone this Github repository `https://github.com/microsoftgraph/msgraph-cli.git`
2. `cd` into the cloned repo and and run `pipenv shell` to activate a virtual environment
3. Install dependencies with `pipenv install`
4. `cd` into `build_scripts/` and run `python install_extensions.py`
5. Use the CLI by running `./mg -h`
6. Generated extensions will have long file paths. You'll need to enable long file paths for Git on Windows with `git config --system core.longpaths true`. You may also need to enable long file paths with the following registry change:

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem
DWORD LongPathsEnabled = 1
```

7. If you're on Windows, you might need to install the `pypiwin32` package. If you don't have it available, you might get an error like below:
```
...\lib\site-packages\portalocker\portalocker.py", line 8, in <module>
    import win32con
ModuleNotFoundError: No module named 'win32con'
```
Run `pip install pypiwin32`
