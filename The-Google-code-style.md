The point of having style guidelines is to have a common vocabulary of coding so people can concentrate on what you're saying rather than on how you're saying it.  
  
### As our new styleguide we use the google style
Here are the documentation pages for that style:  
The 
[html](https://google.github.io/styleguide/pyguide.html) 
and 
[md](https://github.com/google/styleguide/blob/gh-pages/pyguide.md) 
page


## Why we switched  
I communicated at the beginning of the project that we will use PEP8 and automatic enforcement via Black or Darker, sadly after I used many hours setting up the project and linters I got a message from the original programmers of the Project that they are using the google style and use yapf for formatting. That was a mistake on my side since I didn't see the common config files and assumed since it was not adhering to the to date standard in python PEP8 that they did not adhere to any style at all, and since the google style is so uncommon that I never saw it in any project I couldn't recognize it while reading the code.  
  
## Tooling
That brings us to the next topic, since the google style is quite uncommon there is very little tooling that supports linting and formatting code that adheres to the style.

### Formatting
We use the yapf formatter in a "pre-commit hook" to automatically enforce the style on a local level.  
[Wiki article](https://github.com/claassenlab/cellpose/wiki/Formatting-with-yapf)  
  
#### pre-commit hook
A pre-commit hook is a small automation that runs before you commit something.

### Linting
We use pylint with the config [file](https://google.github.io/styleguide/pylintrc) supplied by google.  
Wiki article coming up...