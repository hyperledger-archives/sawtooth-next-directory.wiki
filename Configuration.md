# Configuration

## Deployment to Non-localhost
To deploy the Sawtooth Next Directory to non-localhost (remote server), make a copy of `.env.example` in the root directory and call the name the file `.env`. Set the following .env variables to the IP address/host name hosting the Next Directory:
```
SERVER_HOST=10.0.0.1
DB_HOST=10.0.0.1
HOST=10.0.0.1
```

Travis CI has been setup to deploy the master branch to a remote server once a merge occurs on the branch. Follow these steps to have master branch automatically deploy to a remote server:
1. Generate an SSH keypair to SSH into remote server
2. Clone Sawtooth NEXT Directory repo into your remote server and configure the cloned repo to allow pushes with the following commands:
```       
$ git clone https://github.com/hyperledger/sawtooth-next-directory.git
$ cd sawtooth-next-directory
$ git config --local receive.denyCurrentBranch updateInstead
```

3. Follow the steps here (https://docs.travis-ci.com/user/encrypting-files/) to install the Travis CLI tool. Use the tool to encrypt your SSH private key (change `id_rsa` to the name of your private key):
```
$ travis encrypt-file id_rsa
```

4. Add the output from step 3 to the before_install stage in `.travis.yml`. Here's an example of the output:
```
$ openssl aes-256-cbc -K $encrypted_[hex string]_key -iv $encrypted_[hex string]_iv -in .travis/id_rsa.enc -out .travis/id_rsa -d
```
In the `.travis` folder, replace the id_rsa.enc file with your encrypted private key.

5. Add the following environment variables into Travis repo settings to properly deploy:
```
IP: remote server's IP address
DEPLOY_DIR: location of the cloned Next Directory repo on remote server
DEPLOY_USER: username of the user on the remote server
```

If the Travis build is successful, a docker-compose command will execute to spin up the Next Directory to run with persistent data. However, if the commit message contains the phrase `RESET_NEXT_STORAGE`, the Travis CI deployment will reset the data on the remote server.