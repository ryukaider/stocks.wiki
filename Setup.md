# Prerequisites
## Python3

`sudo apt-get install python3`

`sudo apt-get upgrade python3`

## pip

`sudo apt install python-pip`

## PyTest

`pip3 install pytest`

`python3 -m pytest`

## PostgreSQL

## Add to PYTHONPATH

Linux example, in .bashrc:

`PYTHONPATH="${PYTHONPATH}:/path/to/some/cool/python/package/:/path/to/another/cool/python/package/"`

`export PYTHONPATH`

In PyCharm, can make the directory as "sources root"

## Visual Studio Code

If using Visual Studio Code, this line can be added to `.vscode/settings.json` to prevent warnings:

`"python.autoComplete.extraPaths": ["./stocks"]`
