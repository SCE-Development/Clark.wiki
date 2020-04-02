## How do I update my branch?
See below. Don't include the `$` in your commands.
```bash
$ git status # make sure you dont have any uncommitted changes
$ git checkout dev
$ git pull origin dev
$ git checkout <your branch>
$ git rebase dev
$ git push origin <your branch> --force
```

### When I do `git pull origin dev` I see errors. Help!
To fix this, first make sure you are on the dev branch. Run the commands below:
```bash
$ git fetch origin dev
$ git reset --hard origin/dev
# continue with the git checkout <your branch> step above
```

## How do I check if my branch is up to date?
1. Navigate to the [Core-v4 homepage](https://github.com/SCE-Development/Core-v4)
1. Select your branch from the dropdown menu below:

![dropdown](https://user-images.githubusercontent.com/36345325/78213538-d3aceb80-7467-11ea-95c5-f0619573288c.png)

3. If you see `x commits behind dev` like below, you need you run the steps to update your branch above.

![image](https://user-images.githubusercontent.com/36345325/78213779-71a0b600-7468-11ea-9c62-e3d35ebd1f77.png)

## A test failed. How can I find the problem?
1. A failed test case often looks like below:

![image](https://user-images.githubusercontent.com/36345325/78213701-428a4480-7468-11ea-94c7-b46f1cb565c0.png)

2. That isn't the actual error. Scroll up you'll find the real issue with the test.

## `Module not found.` Help!
![image](https://user-images.githubusercontent.com/36345325/78295403-f202fd80-74e0-11ea-96c2-3090b2cdcd81.png)

You are missing a dependency. Install it with `npm install && npm run server-install`.

## `Can't resolve '../../config/config'.` What do I do??
![image](https://user-images.githubusercontent.com/36345325/78295710-6ccc1880-74e1-11ea-8e34-e9d04e48daa3.png)

You need to run `python setup.py` to generate this file.

## How do I squash commits?
First make sure your dev branch is updated with these commands
```bash
$ git status # make sure you dont have any uncommitted changes
$ git checkout dev
$ git pull origin dev
```
Then, rebase your branch with dev
```bash
$ git checkout <your branch>
$ git rebase -i dev
```
Here, a text editor should pop up. Change all but the top `pick` keyword to `s` to squash your commits. Save the file and resolve the merge conflicts. When the squash command is finished, force push to origin.
```bash
$ git push origin <your branch> --force
```

