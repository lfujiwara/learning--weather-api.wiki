This is a tutorial to build a weather forecast API and deploy it to azure.
# Bootstraping code

```bash
npm i -g @nestjs/cli # Install CLI
nest new weather-api # Create project
code weather-api # Open project in VSCode
git add . && git commit -m bootstrap
```
Follow the first commits on the repo: https://github.com/lfujiwara/learning--weather-api, until "[Add Dockerfile and docker-compose.yml for API](https://github.com/lfujiwara/learning--weather-api/commit/930b0b10fa2174e486295725ac23c9322c8a2e7c)". It will guide you to setup git hooks to format, lint and test, while also including a Dockerfile and Docker Compose files to build images and test them locally.

# Deploying the bootstrap
## Create WebApp on Azure
- Create a new Web App that runs on docker containers.
- Add an application setting (under Settings -> Configuration -> Application settings), with key `WEBSITES_PORT` and value `3000`, this is to tell Azure Web App platform that it should route traffic from port 443 to port 3000 (the default NestJS port).
- Download publish profile.
## Configure repository
- Create an environment called `production` on the repository: Settings -> Environments
	- Add a secret to the **environment**: `AZURE_WEBAPP_PUBLISH_PROFILE` using the contents of the publish profile downloaded earlier.
	- Add a variable to the **environment**: `AZURE_WEBAPP_NAME`, using the name of the Web App you created earlier.
- Create GitHub PAT on https://github.com/settings/tokens, with `write:packages` permission. Also add a reminder to update it on your calendar if you plan to keep using this project.
	- Add the PAT as **repository** secret to the with the key `GHP_PAT` and a **repository** variable with your GitHub username under the `GHP_PAT_OWNER` key, under repository settings -> Security -> Actions.
## Update WebApp configurations
- Go back to Azure, under Deployment -> Deployment Center -> Settings and change settings to:
	- Container type: Single Container
	- Registry Source: Private Registry
	- Server URL: `https://ghcr.io`
	- Login: `GHP_PAT_OWNER` value
	- Password: `GHP_PAT` value
	- Full Image Name and Tag: Either the repository name or literally any image name (maybe even empty), this will be updated by GitHub Actions later.

## Adding actions to the repository
Create a file `.github/workflows/build-deploy.yaml` which contains the instructions for GitHub Actions to build the image from the Dockerfile previously created, push it to GitHub Container Registry and then deploy it to the recently created Azure WebApp, commit and push it. File: https://github.com/lfujiwara/learning--weather-api/commit/2a9c910d59ee12a6a0df37e5bfdf68bf56e8bc72

Great, now all pushes to the `main` branch will trigger a deploy to Azure. You might want to block pushes directly to `main` to prevent precious actions usage minutes from being unnecessarily spent.

# TBD

# Appendix
## Useful links
- NestJS documentation: https://docs.nestjs.com
