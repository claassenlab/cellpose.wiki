To adhere to one common style we want to use yapf to automatically format our code so that we don't have to remember every detail of the google code style.  
  
We are using pre-commit for the automation and yapf-diff for the formatting, the diff is used since we only want to format lines that were changed since the last commit i.e. lines you changed.  

## Installation

I added the tools to the project dependencies, and added a new flag `dev` so you can just install everything we need for the future developement of the project with pip install cellpose[dev] but when cellpose is already installed it will not recognize it so you need to:
1. `pip install -e .`
2. `pip install cellpose[dev]` now all tools should be installed and we can enable the pre-commit hook by:
3. `pre-commit install` now `pre-commit installed at .git\hooks\pre-commit` should be printed to the console.

## Usage

Everything should be set up and working now, you should be able to test the new pre-commit hook with:  
`pre-commit`  
you can run the command always if you want to run the pre-commit workflow without trying to commit anything.  

Now every time you commit something with `git commit -m "..."` the workflow will run to format your files.  
That leads it to **FAIL!** that is expected and correct.  
  
It will print out what files were formatted, these need to be added to the commit again with  
`git add ...` you can also look up what files where changed,  
by typing `git status` that will show you the changed files typically in red.  
Just add them to the commit and try to commit again.

## Documentation

Here you will find the documentation of [yapf](https://github.com/google/yapf) and [pre-commit](https://pre-commit.com/).