# Development

## Bible Quiz Admin: Front End

Bible Quiz Admin Frontend is built on top of EmberJS. Workflow must comply with the standard EmberJS workflow:

- Use `ember server` during development
- Use `ember build -p --output-path '../dist/'` to build production ready package

`build.sh` is the shortcut for `ember build -p --output-path '../dist/'`

## Bible Quiz Admin: Back End

Boot the KoaJS powered server on your local machine.
```
PORT=5000 ./runserver.js
```
Static assets (JS, CSS, HTML, Images) are read from directory `frontend/dist` (as NODE_ENV flat is not `production`)

# Deployment

Deployment environment is Heroku. Deployment steps:

1. Provided that a feature branch is available and ready for deployment, for example: `feature/login`
1. Switch to local branch `heroku` but don't pull from remote `heroku`
```
git checkout heroku
```
1. Merge local feature branch (`feature/login`) to local `heroku`:
```
git merge feature/login
```
1. If changes involve Front End UI, perform the Ember build
```
ember build -p --output-path '../dist/'
```
and commit the output in the project `dist` directory
```
cd ..
git add dist
git commit -m 'Build and deploy'
```
1. Deploy to Heroku with the standard Heroku push
```
git push heroku heroku:master
```
1. If everything is correct, create a pull request to merge feature branch `feature/login` with `master`