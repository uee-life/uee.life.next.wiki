## Software Needed
* VSCode
* NodeJS LTS (v20.14.0)
* Github Desktop
* Chrome Extension, Vue Devtools: https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd

## Setup Steps
* Install the above software
* Log into Github Desktop, using your github account
* Add the uee.life.next repository to your repository list
* Select "Add > Clone Repository"

![image](https://github.com/uee-life/uee.life.next/assets/22139968/0593c404-2d77-4860-8646-d6b9cf167579)

* Select the right repository under github.com, and choose a local file path. Click clone.

![image](https://github.com/uee-life/uee.life.next/assets/22139968/3e119514-ff48-40c8-9568-d52a18ad6419)

* In VSCode, install the following extensions: Vue Language Features, Docker
* Add the folder you cloned into to the workspace
* In VSCode, open the terminal, then cd into the "app" directory, then run `npm install`:

![image](https://github.com/uee-life/uee.life.next/assets/22139968/4c7aa425-c71e-4f19-a60f-4ddb49a72d5e)

* Ensure you have populated the required configuration files: app/config.json and app/server/config/db_config.js
* Once installed, run `npm run dev` to start the server. Optionally add `-- -o` to automatically open the browser to the app

## Branching, working and pull requests
* Find a task you wish to complete in the project board.
* Open the task, and click on the "create a branch" option to create a new branch

![image](https://github.com/uee-life/uee.life.next/assets/22139968/39b58460-7b15-4cd2-a8c4-c8e34373c261)

* Adjust the name if necessary, and make sure you set the "Branch source" to be "dev". Also select "open branch with Github Desktop".

![image](https://github.com/uee-life/uee.life.next/assets/22139968/fb8848b2-f74b-4400-aeb7-21a6a6a3fa5f)

* After clicking create branch, you should find yourself in github desktop. Click "Fetch Origin", then select your new branch in the current branch dropdown.
* You are now ready to code! Do the thing, and when you are ready, proceed to...
* In your branch, enter a description, and commit your code. Do this as often as necessary to save your code state.
* Once the code is complete, it's time for a pull request. Click preview pull request, and make sure you set the target to be "Dev"

![image](https://github.com/uee-life/uee.life.next/assets/22139968/501702a5-db03-45be-a797-3f52ae8c7aaf)

* Click to create the pull request, which should take you to github.com to finalize.
* Once created, let Dave know, and he will check the code, and merge the code if it is good to go!



