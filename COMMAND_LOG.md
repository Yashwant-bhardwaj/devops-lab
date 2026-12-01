# DevOps Lab Command Log & Version History (Practical 1.6)

Repository inspected: C:\Users\HP\Desktop\Git_Practical

## 1. Git Commands Used
`powershell
git --version
git status
git branch -a
git remote -v
git log --oneline
`

### Observed Repository State (Before Documentation Commit)
- git status:
`
On branch master
nothing to commit, working tree clean

`
- git branch -a:
`
  feature-branch
* master

`
- git remote -v:
`
(no remote configured yet)
`
- git log --oneline:
`
e39184a Feature added
494c96d Initial commit

`

## 2. Jenkins & CI/CD Commands Used
`powershell
java -version
java "-Djenkins.install.runSetupWizard=false" -jar C:\Users\HP\jenkins\jenkins.war --httpPort=8080
python -m pytest -v C:\Users\HP\Desktop\Python_Practical\test_app.py
docker build -t flask-devops-app:lab41 .
kubectl apply -f deployment.yaml -f service.yaml
kubectl rollout status deployment/jenkins-cd-web --timeout=90s
trivy fs --scanners vuln,secret --severity HIGH,CRITICAL --exit-code 1 C:\Users\HP\Desktop\Python_Practical
`

*(All credentials, tokens, and passwords are omitted from version control.)*
