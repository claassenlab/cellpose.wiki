To adhere to one common style we want to use yapf to automatically format our code so that we don't have to remember every detail of the google code style.  
  
We are using pre-commit for the automation and yapf-diff for the formatting, the diff is used since we only want to format lines that were changed since the last commit i.e. lines you changed.  

#### 

## Installation

to install our new automation follow the steps one by one, 
best copy the commands provided directly to the command line.

1. go into the folder containing cellpose and open a teminal
1. `git checkout main` - checkout the main branch   
1. `pip install -e .` - **WITH DOT (`.`) AT THE END** installs the new dependency profiles (this will uninstall and reinstall cellpose)  
 
1. windows/linux (bash): `pip install cellpose[dev]` **|** mac (zsh): `pip install 'cellpose[dev]'` **|** This installs the dependencies of the **'dev'** profile, it includes all profiles we need for developement, like the **'gui'** and **'test'** profiles so we don't need to install them individually.
1. `pre-commit install` now `pre-commit installed at .git/hooks/pre-commit` should be printed to the console.

I added the tools to the project dependencies, and added a new flag `dev` so you can just install everything we need for the future developement of the project with pip install cellpose[dev] so if you have new dependencies add them to the setup.py and check whether it is in the correct array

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