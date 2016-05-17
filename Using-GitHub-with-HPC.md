1. Set your name and email (make sure the email is tied to your GitHub account).

    ```git config --global user.name <YOUR_NAME>```

    ```git config --global user.email <YOUR_EMAIL>```
    
  * To check global variables, use `git config -l`

2. Adding your HPC user SSH key to the ssh-agent

    ```eval `ssh-agent -s` ```

    ```ssh-add ~/.ssh/id_rsa```
    
3. [Add the SSH key to your GitHub account.](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account)