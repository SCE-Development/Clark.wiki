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

2. That isn't the actual error. Scroll up in the terminal and you'll find the real issue with the test.

## Help I'm getting this `Module not found` error!
![image](https://user-images.githubusercontent.com/36345325/78295403-f202fd80-74e0-11ea-96c2-3090b2cdcd81.png)

You are missing a dependency. Install it with `npm install && npm run server-install`.

## What do I do when I encounter `Can't resolve '../../config/config'`?
![image](https://user-images.githubusercontent.com/36345325/78295710-6ccc1880-74e1-11ea-8e34-e9d04e48daa3.png)

You need to run `python setup.py` to generate this file.

## How do I squash commits?
1. Type this command
```bash
$ git rebase -i dev
```
2. Here, a text editor (typically vim) should pop up. 

    Small lesson on vim: press `i` to enter insert mode (normal document editing) and press `esc` to enter command mode. To edit the text, press `i` and 
    use the arrow keys to navigate around and backspace to delete characters. To save your work, you need to go back to command mode by pressing `esc`. 
    Then, type `:wq` to save the editor. [A small cheatsheet can be found here](https://www.fprintf.net/vimCheatSheet.html)

    Change all but the top `pick` keyword to `s` to squash your commits. An example of this file is shown below.

    ![](https://cdn.discordapp.com/attachments/678026288916725810/695384486346489948/unknown.png)

3. Save the file. There may or may not be merge conflicts for you to resolve. Once the conflicts are resolved and the branch is done rebasing, force push to origin.
    ```bash
    $ git push origin <your branch> --force
    ```

## Travis failed! What happened? 
#### Option 1
Your code is bad
#### Option 2
[This is a TravisCI problem.](https://docs.travis-ci.com/user/common-build-problems/) Just click on the `details` to view more details on the build. Then, click on `the build` and then `restart build`. Screenshots can be seen below. 

1. Click `the build` here<br/>
![the build](https://media.discordapp.net/attachments/693698635988336691/700232020617461861/unknown.png)
1. Click `restart build` here<br/>
![restart build](https://media.discordapp.net/attachments/693698635988336691/700232059016445962/unknown.png)

## How do I review a Dependabot PR?
If it fails travis, rerun the travis test and it if fails again, close the PR. Otherwise:
1. `git fetch`
1. `git checkout dependabot/<dependabot branch>`
1. delete `node_modules/`
1. `npm install`
1. Run the website using these commands (in separate terminals) or [clicky for more information](https://github.com/SCE-Development/Core-v4/wiki/Getting-Started#frontend-and-mongodb) 
    ```
    npm run server
    npm start
    mongod
    ``` 
1. If the website pops up without an issue, approve. Otherwise, make a comment with a screenshot on the error.