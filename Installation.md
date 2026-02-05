# Installing Newton

## Python Requirement
Ensure you are using `python >= 3.12`

## Downloading
Use `git clone https://github.com/GrayWhaleAI/newton.git` somewhere you want Newton to live. A folder of dependencies or dev folder
might make sense, should also be fine to have in a project, just be careful when trying to utilize it in git hub repos. (should be fine mostly)

## Using a virtual environment
Using either `uv` or `python` create a new virtual environment

### UV
`uv venv` -> This will create a folder called `.venv` inside of your project where dependencies will go

### Python
`python -m venv .venv` -> This will create a new virtual environment called `.venv` 

### Activating
`source .venv/bin/activate` if you optionally named the virtual environment something else use that instead `source <custom_name>/bin/activate`

## Installing newton
After activating your virtual environment, enter the newton directory. `cd newton` if it is in a folder in your current dir.

Then type `uv pip install -e .`(For UV) or `pip install -e .` (For Python)

## Newton should now be installed into your virtual environment and usable inside of your code
```python
from genius import GeniusManager
```
If you put this code in a file and run it you should see no errors.