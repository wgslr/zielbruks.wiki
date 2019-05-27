
Travis offers [3 ways](https://docs.travis-ci.com/user/encryption-keys/) of passing confidential data to scripts
1. secure environment variables - created in web UI or via the console client
2. encrypted key:value pairs - created with the CLI's command `travis encrypt`. The command produces an encyrpted string which can be used in various places of .travis-ci and will be expanded during execution to correct values
3. encrypted files - only one per repository (encrypt a .tar if you need more), which can be decrypted during execution thanks to presence of environment variables with correct keys. Created with `travis encrypt-file`


At the time of writing this project uses
- method (1) - for storing the ssh username and address of server to which code is deployed
- method (3) - for providing deployment job with the ssh private key, as environemtn variables this long are not permitted by Travis