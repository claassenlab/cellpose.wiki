To adhere to one common style we want to use yapf to automatically format our code so that we don't have to remember every detail of the google code style.  
  
We are using pre-commit for the automation and yapf-diff for the formatting, the diff is used since we only want to format lines that were changed since the last commit i.e. lines you changed.  


## pre-commit hook
A pre-commit hook is a small automation that always runs when you try to commit something. It stops the git commit command and runs a little script, in our case we run the code formatter. If all checks pass the commit is successful otherwise you can't commit.  
  
That means if the code formatter finds that the code you are trying to commit isn't in the correct style it will not allow you to commit it to our repo. Instead it will change your code and you will have to add its changes to your commit otherwise it will try to stop you from committing unformatted code and send an assasin after you.

## Installation

to install our new automation follow the steps one by one, 
best copy the commands provided directly to the command line.

1. go into the folder containing cellpose and open a terminal
1. `conda activate cellpose` - activate the cellpose env 
1. `git checkout main` - checkout the main branch   
1. `pip install -e .` - **WITH DOT (`.`) AT THE END** installs the new dependency profiles (this will uninstall and reinstall cellpose)  
 
1. windows/linux (bash): `pip install cellpose[dev]` **|** mac (zsh): `pip install 'cellpose[dev]'` **|** This installs the dependencies of the **'dev'** profile, it combines/includes all profiles we need for development, like the **'gui'** and **'test'** profiles so we don't need to install them individually.  
1. `pre-commit install` **|** now "pre-commit installed at .git/hooks/pre-commit" should be printed to the console.  
  
This enables the automation which means everything is set up now and you can start using it.


## Usage

Everything should be set up now.

Now every time you **commit** something the workflow will run to format your files.  
  
But now you can only commit something if you have the cellpose conda environment activated `conda activate cellpose`  
### Command line

After you try to commit something with `git commit -m "Commit-message"`, it should look something like this:  
  
![image](https://github.com/claassenlab/cellpose/assets/106752041/866757bf-f3c5-41ae-882a-730cab9fe6e4)
  
This is exactly how it should work, it stops you from committing non-formatted code.  
  
    
Now you can just add the formatted files back to the commit and it will work.
  
![image](https://github.com/claassenlab/cellpose/assets/106752041/b6f30e71-746a-4115-935d-c64d0c17b695)
  
  
### Pycharm

In Pycharm go to the commit tab on the left and add all files you want to commit, add a commit message and click commit  
![image](https://github.com/claassenlab/cellpose/assets/106752041/450342ae-e976-435e-906d-a4c9257de2b6)  
  
The failure message will be printed on the bottom left:  
![image](https://github.com/claassenlab/cellpose/assets/106752041/6d38b2f9-125f-4dbd-88e1-ffca87cc8519)  
If you click on it it will show you the same error message as you can see in the command line part:  
![image](https://github.com/claassenlab/cellpose/assets/106752041/5879980c-37c3-4bc5-84b0-57842f1f0b7e)
  
Now just click commit again and it should work.

### Running the formatting without committing something 
If you want to test whether the pre-commit hook works or want to run the formatter while working on code etc. you can:  
1. **add** all files you want to format to git and then run:
1. `pre-commit` in the terminal  
  
This will just run the automation of the pre-commit hook, so don't worry this will not commit anything.  

## Troubleshooting  
If it fails it can be just the normal formatting working as expected, see [Usage]
  
I will expand the following section as errors are reported to me:
Until now there was only one error.

* If you don't have the conda cellpose environment activated in the terminal or pycharm you are trying to commit from it will fail (error message coming soon) as the formatter needs the python packages of cellpose.


## Documentation

Here you will find the documentation of [yapf](https://github.com/google/yapf) and [pre-commit](https://pre-commit.com/).