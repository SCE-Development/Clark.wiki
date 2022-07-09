## Cloning the Repository
Before cloning the repository, follow these steps to [install Node](https://nodejs.org/en/download/) and install MongoDB.


### Install MongoDB
To do this, we will install docker as it makes running MongoDB really easy.
- Install for Windows [here](https://docs.docker.com/desktop/windows/install/)
- Install for Mac [here](https://docs.docker.com/desktop/mac/install/)
- Install for Linux [here](https://docs.docker.com/desktop/linux/install/)

Ensure docker is installed and you can run `docker ps` in the terminal with no errors.

Next, we need to create a volume for MongoDB to be stored in. Do this with:
```
docker volume create mongodb_data
```

Finally we can run MongoDB with
```
docker run -p 27017:27017 -v mongodb_data:/data/db -d mongo:latest
```

MongoDB will run in the background with port 27017 exposed. To rerun mongo later, you only need to do the `docker run` command.

### Clone Core-v4
Once you have installed the above stuff, we can move onto the next steps. To download and set up the repo, simply copy and paste this into your terminal.
```
git clone https://github.com/SCE-Development/Core-v4.git
cd Core-v4
npm install
npm run server-install
```
If you find that git is not installed, you can [install it here](https://git-scm.com/downloads).

## Running setup.py
Core-v4 makes use of the [SCE-RPC repository](https://github.com/jerrylee17/printingRPC) to print paper and write to the LED sign. Running `setup.py` takes care of setting the repo up for you. Ensure you have python3 installed and run the script with:
```sh
# if macOS or linux:
python3 setup.py
# if Windows:
python setup.py
```

## Running the Application
### Frontend Only
To simply run the application's frontend, paste the below command into your terminal.
```
npm run start
```
Shortly after, a window in your browser will open with the website on `localhost:3000`.

### Frontend, Backend and MongoDB
To get our database up and running, you can first run MongoDB with:
```
mongod
```
In another new terminal window or tab, run the application with the command below:
```
npm run server
```
In yet another new terminal window or tab, run the application with the command below:
```
npm start
```
After some time, the application will load in the browser's terminal.

## Creating an Account
1. In the topmost directory of `Core-v4`, run
```
npm run create-user
```
Follow the prompts and if the website is running from the steps above, you should be able to login with this created account.

## Setting Up GMail (Skip if you are a new dev member!)
*Pre-requisite: you will need a Google Cloud Platform project setup to complete this section.*
  1. Create a new `config.json` file in the `/api/config/` directory by simply making a copy of the existing `config.example.json` and renaming it.
  1. Open a terminal window and run:
      ```
      npm run generate-token
      ```
  1. Before anything, you must have a GCP project setup. The first 2 steps will prompt you for Client ID & Secret keys, obtain from [https://console.cloud.google.com/](https://console.cloud.google.com/) under the API Credentials section. Some GCP consoles look differently, so the info we need can be found in either of these:

      - ![api-credentials](https://user-images.githubusercontent.com/36345325/83360935-d2018600-a339-11ea-8650-a28bc4c18ba7.png) ![api-credentials](https://user-images.githubusercontent.com/42355738/87125753-e0e42e00-c23f-11ea-8ba7-b4c53bd91424.png)
  1. The third step will prompt you to visit a link and get an auth code. You'll need to first authorize your GCP project, then copy the value in this text input, paste it into the server terminal and hit enter. 
      - ![image](https://user-images.githubusercontent.com/36345325/83361205-d6c73980-a33b-11ea-8d69-24b1fa0898e8.png)
  1. A `token.json` file should be created under `/api/config/` and you're now good to go, let's see your authorization token being used. In a terminal window use the command: (*make sure you have 2 other terminal windows running the frontend and mongoDB*)
      ```
      NODE_ENV=production npm run server
      ```
  1. Create an account with a fake email.
      - ![fake-email](https://user-images.githubusercontent.com/36345325/83361021-68ce4280-a33a-11ea-8c4b-ab12140fab6c.png)
  1. If you are taken to the confirmation page saying "Your application has submitted!", then you're good to go. 
      - *Since signing up with a fake email, you won't be able to see the actual verification email.*

- Note: you need access into the sce.sjsu@gmail.com email account in order to set this up.
- Note: If you need to repeat this process, delete any existing token.js file.

## Setting up RFID server (Skip if you are a new dev member!)
Prerequisites: Find the `AWS-IOT` folder in the shared google drive folder and download it.
1. Drag and drop the `AWS-IOT` folder into `Core-v4/api/`
2. Run `npm start`, `npm run server` and `mongod` commands in separate terminals
3. Login into the website as an admin and go to RFID Manager
4. Follow the instructions on how to [setup ESP32](https://github.com/SCE-Development/Centauri#readme)
## Having trouble?
Post any relevant screenshots in #development in the SCE Slack and we'll sort it out.