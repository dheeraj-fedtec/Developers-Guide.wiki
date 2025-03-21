# Overview

The React JS application contains the front-end code for the AmeriCorps member portal and the backend for the front end. To build this application you will need

* .NET 8.0
* node version 20.11.1
* Setup a PAT to access GitHub's artifactory.

## Setting up .NET 8.0
If not already installed, get .NET 8 from [here](https://dotnet.microsoft.com/en-us/download/dotnet/8.0). You will also need an appropriate IDE. The solution has been tested with Visual Studio 2022, Visual Studio Code, and Rider.

## Setting up Node
It is recommended to get [nvm](https://github.com/coreybutler/nvm-windows). Once nvm is installed, download node version 20.11.1:

`nvm install 20.11.1` 
<br/>
`nvm use 10.11.1`

## Setting up PAT
This is done through your GitHub account. To do so, follow [this guide](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) to create one. Choose `Classic` token, permission `read:packages` suffices. Once your token is generated, store it in a secure place as you will need it.

The project has a `NuGet.config` file that reads your PAT from the environment variables. Hence, create these environment variables:

`GITHUB_FT_USERNAME` Set this to your GitHub username. 
<br/>
`GITHUB_FT_TOKEN` Set this to the PAT generated.

If these environment variables are not in place, Visual Studio will prompt for credentials to access the artifactory. Your GitHub username and your PAT are those credentials.

## Running the Project

Since the project runs a front-end and a back-end, these need to be launched independently. To run the backend, launch the project as any other .NET project.

To run the front-end, you will need to first install the node dependencies. To do so, navigate to `{solution location}/AmeriCorps.MemberPortal/ClientApp`, and from there run

```
npm i
npm run build
npm run dev
```
The first two commands, `npm i` and `npm run build` are only needed when there are packages added to the project. If no new packages are added, only `npm run dev` is enough.

After the frontend launches, the application will be running.

## Connecting to the Backend

For Local Development, if your services are running on local machine, and you want portal to consume that local service you need to specify service url in the vite.config.js by updating the target url

```
server: {
    proxy: {
      '/api': {
        target: 'https://app-memberportal-dev-001.azurewebsites.net/api',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
  }
```

## Routing

Navigating through the application is managed via a centralized route configuration. The URLs for different pages are defined in {solution location}/AmeriCorps.MemberPortal/ClientApp/src/utils/Routes.ts. Each route is mapped to a corresponding component, which can be found in ~/src/App.jsx.