## Cloning the Repository
Clone the SCE dev tool and follow the guide for setup: https://github.com/SCE-Development/SCE-CLI#setup

```
sce clone c

cd Clark

sce link c
```


### Running MongoDB
1. Install docker:
  - Install for Windows [here](https://docs.docker.com/desktop/windows/install/)
  - Install for Mac [here](https://docs.docker.com/desktop/mac/install/)
  - Install for Linux [here](https://docs.docker.com/desktop/linux/install/)
2. run mongodb with:
```
sce run mongo
```

## Running setup.py
Ensure you have python3 installed and run the script with:
```sh
# if macOS or linux:
python3 setup.py
# if Windows:
python setup.py
```

## Running the Application
### Running with the sce tool
skip the below sections, just do
```
sce run c
```

the frontend will be visible at both http://localhost and http://localhost:3000. the backend can be seen at http://localhost:8080

### Frontend Only
To simply run the application's frontend, paste the below command into your terminal.
```
npm run start
```
Shortly after, a window in your browser will open with the website on `http://localhost:3000`.

### Frontend and Backend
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
If that throws an error, you can also run
```
sce create <access-level> 
```
to create a user. Default access level is `admin`; you can also specify `officer`, `member`, or `nonmember`. Follow the prompts and if the website is running from the steps above, you should be able to login with this created account.
## Setting Up GMail (Skip if you are a new dev member!)
*Pre-requisite: you will need a Google Cloud Platform project setup to complete this section.*


1. Before anything, you must have a GCP(Google Cloud Project) setup. 
    - Create a Google Cloud Account
    - Start a new project
    - Follow the prompts, make sure to select `External` in the Audience section to allow for testing
    - We can now create Clients in our app, navigate to `Clients` in the left side nav bar to create one
    - Add `https://developers.google.com/oauthplayground` the Authorized redirect URIs to allow OAuth 2.0 Playground to act as the client app and simulate the authorization flow. 
    - We should now see the client appear under the `Clients` section

2. Select the client we created to obtain `Client ID` and `Client Secret`.

3. Create a new `config.json` file in the `/api/config/` directory by simply making a copy of the existing `config.example.json` and renaming copy to `config.json`.
    - Ensure in the USER in `config.json` is the email you plan on using to send the verification email from. 

4. Open a terminal window and run:
    ```
    npm run generate-token
    ```
    - The terminal will prompt for `Client ID`, then the `Client Secret`, copy the `Client ID` and `Client Secret` obtained earlier from Google Cloud.
    - If the command throws an error, run `npm run server-install` and try again.

5. You should now see the third prompt, asking you to visit a link and get an `Authorization code`. Before you copy the `Authorization code`, ensure you have selected and authorized the APIs needed in Step 1.
    - In this example we are looking to send a verification email.
    - We can use the search function to find mail related APIs
<img width="300" height="600" alt="image" src="https://github.com/user-attachments/assets/32e865dc-e552-4c05-b7fd-b3736a31f4ca" />
    - Select the one you feel appropriate 
    - Click `Authorize APIs`

6. We can now give the `Authorization Code` to the prompt. 
    - ![image](https://user-images.githubusercontent.com/36345325/83361205-d6c73980-a33b-11ea-8d69-24b1fa0898e8.png)

7. A `token.json` file should be created under `/api/config/`, you should see your authorization token being used there. In a terminal window use the command: (*make sure you have 2 other terminal windows running the frontend and mongoDB, or one window running the full stack with `sce run c`*)
<img width="1200" height="80" alt="image" src="https://github.com/user-attachments/assets/c73a17fe-d49c-4b3d-a09e-9b27c421c594" />

    - If the command throws an error, you can simply change the `NODE_ENV` variables inside `docker-config.yml`

```
NODE_ENV=production npm run server
```

8. Now test it by sending an email to yourself! To do this, log in using the credentials you get from the Creating an Account section. Press on the Admin button in the header row. Press the Edit Profile button in the side row, then and press the Resend button to send the verification email.
    - Ensure your `config.json`'s `googleApiKeys` section looks something like this
<img width="1201" height="195" alt="image" src="https://github.com/user-attachments/assets/d469a939-25b6-4f18-aa40-575bd867e208" />

9. If you see an email in your inbox from yourself, it worked!. 
    - If you do not, ensure `config.json` has `USER` set to the email you want to be sending the email from.

- Note: If you need to repeat this process, delete any existing token.js file.

## Setting up Captcha (Skip if you dont know what this is)
- Create a v2 captcha key pair like below:
<img width="1385" height="1187" alt="image" src="https://github.com/user-attachments/assets/4198b308-452c-4d03-afac-ca3da6dee64e" />
- copy the site key into the src/config/config.json
```json
{
  "sitekey": "SITEKEY_VALUE_HERE"
}
```
- copy the secret key into the api/config/config.json, specifically `CAPTCHA_SECRET_KEY` value in the `googleApiKeys` object.

## Having trouble?
Post any relevant screenshots in #development in the SCE Slack and we'll sort it out.