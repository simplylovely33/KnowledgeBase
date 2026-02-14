
# Git
This is a README for recording the knowledge about ***Git*** usage.

First, we need to configure the global git `user.name` and `user.email` before upload repository
```
git config --global user.email "USER_EMAIL"
git config --global user.name "USER_NAME"
```
Upload the local file into the remote repository
```
git init
git remote add origin GIT_HTTPS_ADDRESS
git status
git add YOUR_UPLOAD_FILES
git commit -m "first commit"
git push --set-upstream origin master
```
merge the local file into the remote repository
```
git config pull.rebase false
git pull origin BRANCH
git add .
git commit -m "COMMIT INFO"
git push origin BRANCH
```