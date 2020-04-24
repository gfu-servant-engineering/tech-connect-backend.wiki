# Basic Environment Setup
This will take you through a step-by-step setup on how you can begin working on the repository with a working environment on a specific OS.
## Linux Ubuntu

Node v12.x is required, use these commands do download and install:
```shell
$ curl -sL https://deb.nodesource.com/setup_12.x | sudo -E bash -
$ sudo apt-get install -y nodejs
```
We will also be using Yarn as the main package manager, install the latest stable version:
```shell
$ curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
$ sudo apt update && sudo apt install yarn
```
Next, clone the repository somewhere on your disk and install the necessary node packages:
```bash
$ git clone https://github.com/gfu-servant-engineering/tech-connect-backend.git
$ cd tech-connect-backend
$ yarn
```

Note: You must run `$ yarn` every time a new package is added to `package.json` to update your local packages in `node_modules`

The last step is placing a file with environment variables to access the locally hosted Strapi server. For this, developers should have been invited to a shared LastPass folder with the information for this part. Find the 'Backend Environment Variables - Tech Connect' in the LastPass folder and follow the directions listed.

After that final step, you should be good to run `$ yarn develop` to bring up a live locally hosted Strapi server at http://localhost:1337/