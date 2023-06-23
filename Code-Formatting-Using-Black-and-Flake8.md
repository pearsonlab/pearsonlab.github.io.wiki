A GitHub action has been set up to test the code format for every `git push` on `main` and `dev` branch, so it is better to fix the code format error before pushing the code.

# Install dependencies
Run `pip install -e .[lint]` in terminal 

# Before pushing your code to dev or main branch
You should locate at root directory of Improv to trigger the black and flake8 customized configuration. Otherwise both will use their default configuration and cause potential conflict 

### 1. Use black to automatically format code

Run `black path_to_your_file` 

Or you can run `black .` to format all the .py file under the root directory

### 2. Use flake8 to catch remaining code format error
Run `flake8 path_to_your_file`

then manually fix all reported format error 

### 3. Use black to check the code again
`black path_to_your_file`

# After pushing your code 
If there is any test failed in the action, fix flake8 error reported in the actions, redo steps in 'Before commit your code' section and push again

