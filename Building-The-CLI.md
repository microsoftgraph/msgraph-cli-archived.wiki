Building the Windows MSI
========================

This document provides instructions on creating the MSI.

Prerequisites
-------------

See setting up your build environment for more prerequisites.

1. You are required to have Python 3 installed as the default version of Python.

1. You need virtualenv setup. https://pypi.org/project/virtualenv/. Run `pip3 install virtualenv` to install the tool. Next run `virtual venv` to create the environment.

1. Turn on the '.NET Framework 3.5' Windows Feature (required for WIX Toolset).

2. Install 'WIX Toolset build tools' if not already installed. (e.g. WiX v3.10.3)
    http://wixtoolset.org/releases/. This is optional as the build scripts download the toolset.

3. Get Git for Windows (it has several tools used for the build).
    - https://github.com/git-for-windows/git/releases/download/v2.12.2.windows.1/Git-2.12.2-32-bit.exe
    - Choose the 'Use Git and optional Unix tools from the Windows Command Prompt' option.

4. Install 'Microsoft Build Tools 2015'.
    https://www.microsoft.com/download/details.aspx?id=48159

5. Clone the repository.
    - git clone https://github.com/microsoftgraph/msgraph-cli

6. Install autorest-beta with npm `npm install -g @autorest/autorest`.

Note: The above can be done on a Windows 10 VM.

Building
--------
1. Setup your virtual environment. Go to `./venv/scripts` and run `activate.bat`.

1. cd into `src/msgraph-cli-core`, `src/msgraph-cli` and `src/msgraph-core` and run `python setup.py sdist bdist_wheel`

2. Generate and build the CLI extensions for Microsoft Graph. First run `python generate_extensions.py` from the repo root. This will generate the CLI extension using autorest-beta. Now we need to build the extensions. Run `python build_extensions.py`. This will results in a distributable wheel file.

2. Set the `CLI_VERSION` environment variable. For example, `$env:CLI_VERSION = '0.1.0'` if using PowerShell.

3. Run `build_scripts\windows\scripts\build.cmd`.

4. The unsigned MSI will be in the `.\out` folder.
