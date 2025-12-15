# PD-Bandwidth-and-Q

Check out the interactive one, I think its nice. If that doesn't work, the non-interactive one should

Not sure this deserves a repo, but it has come up twice

## Installation

1. Create and get into a python virtual environment

This can be done by writing `python -m venv virtualenv` in terminal inside the directory you download. This uses a python module called `venv` which creates python virtual environments to make a virtual environment in a folder called `virtualenv`.

Now get into the environment by typing `source virtualenv/bin/activate`. This calls a script that puts you into the virtual environment you created (you can get out by writing `deactivate`)

2. Install dependencies

Once you are in your virtual environment, run

`pip install -r requirements.txt`

This installs all of the packages I used when writing this to your virtual environment.

3. Open the jupyter notebook

Now while you're in the virtual environment, run

`jupyter notebook`

This should launch a browser session where you can start running one of the `.ipynb` files
