# How do I update my branch?
See below. Don't include the `$` in your commands.
```bash
$ git status # make sure you dont have any uncommitted changes
$ git checkout dev
$ git pull origin dev
$ git checkout <your branch>
$ git rebase dev
```

# How do I check if my branch is up to date?
1. Navigate to the [Core-v4 homepage](https://github.com/SCE-Development/Core-v4)
1. Select your branch from the dropdown menu below:

![dropdown](https://user-images.githubusercontent.com/36345325/78213538-d3aceb80-7467-11ea-95c5-f0619573288c.png)

3. If you see `x commits behind dev` like below, you need you run the steps to update your branch above.

![image](https://user-images.githubusercontent.com/36345325/78213603-0e168880-7468-11ea-8942-a7e0a66e84ab.png)

# A test failed. How can I find the problem?
1. A failed test case often looks like below:

![image](https://user-images.githubusercontent.com/36345325/78213701-428a4480-7468-11ea-94c7-b46f1cb565c0.png)

2. That isn't the actual error. Scroll up you'll find the real issue with the test.