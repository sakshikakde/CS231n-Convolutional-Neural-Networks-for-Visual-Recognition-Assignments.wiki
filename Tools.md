# Google colab with git
### 1. Mounting the drive  
`from google.colab import drive`       
`drive.mount('/content/gdrive') ` 

### 2. Go to the assigment folder
`%cd cs231n/assignments/  `

### 3. Initialize git and set the config parameters
`! git config user.name "your name"`       
`! git config user.email "youremail@xyz.com"`

### 4. Add remote repo
 `! git remote add origin https://your_github_id:your_github_password@github.com/your_github_id/github_repo_name`

### 5. Add files to git, commit, and push
example:       
`! touch README.md `      
`! git add README.md`     
`! git commit -m "first commit"`      
`! git push -u origin master`
