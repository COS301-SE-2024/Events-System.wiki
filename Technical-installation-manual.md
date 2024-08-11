# [Not so] Technical installation Manual

Let's get you **up and running!**.
## Introduction
The Events System is a comprehensive application that integrates a frontend built with Angular and a backend powered by Spring Boot. To get started with the system, you need to set up both the frontend and backend environments. For the frontend, you will need to install Node.js (version 20.0 or above) and npm, which comes bundled with Node.js. Additionally, the Nx CLI should be installed globally using the command [npm install -g nx]. For the backend, ensure that you have the Java JDK (version 21 or above) installed. Once these dependencies are in place, you can clone the repository, install the necessary npm packages, and set up the Nx workspace to serve the Angular frontend locally. The Spring Boot backend will require configuration and setup to connect to a PostgreSQL database, which is deployed on AWS Beanstalk. The frontend is deployed on Cloudflare Pages, and the backend is hosted on Google Cloud Platform (GCP). With these installations and configurations, you will be ready to run and develop the Events System locally.

## Getting Started

To get started, go to our **[Official github](https://github.com/COS301-SE-2024/Events-System)**.

Or clone our repo using the **[github desktop app](https://desktop.github.com)**.

Create your clone using the following link:
```bash
  https://github.com/COS301-SE-2024/Events-System.git
```


Or using the **Github CLI**:
```bash
gh repo clone COS301-SE-2024/Events-System.
```

### Prerequisites
#### package manager

For this project, we will be using npm, it comes with the installation of Node

- [Node.js](https://nodejs.org/en/download/) version 20.0 or above:
  - When installing Node.js, you are recommended to check all checkboxes related to dependencies.
- [npm](https://www.npmjs.com/get-npm) (which comes with Node.s).
- [Nx CLI](https://nx.dev/latest/angular/getting-started/intro) globally using the command `npm install -g nx`.
- [Java JDK](https://www.oracle.com/java/technologies/javase-jdk-downloads.html) version 17 or above for the Spring backend.

## What's next?

With the repository cloned locally, let's install our dependencies!

1. Navigate to the root of the project directory.
  > ```bash
  > cd Events-System
  > ```
> 1.1. Delete node_modules and package-lock.json files
2. install npm dependencies.
  >```bash
  >npm install
  >```
3. install `@nrwl/angular` as a dev dependency.
  > ```bash
  > npm install --save-dev @nrwl/angular
  > ```
4. install `nx@latest` globally.
  > ```bash
  > npm install --global nx@latest
  > ```
5. Serve the Site locally.
  > ```bash
  > nx serve
  > ```

#### Troubleshooting

if you run into an error similar to: The current directory isn't part of an Nx workspace.

please run the following command:
```bash
  cd Events-System
```

#### Troubleshooting
if you run into an error similar to: command nx unrecognized

please make sure npm is set in your PATH environment variable.

#### Troubleshooting
if you run into an error similar to:  cannot be loaded because running scripts is disabled on this system

please make sure to run powershell as administrator and run:
```bash
  Set-Exx`ecutionPolicy -ExecutionPolicy Unrestricted
```

#### ON success

NX will serve the site to [localhost](http://localhost:4200) and you can view the site in your browser.



Let's run the backend

1. Contact bieber.capstone@gmail.com with Subject (properties) to get the applications.properties file containing all credentials, paste the credentials into applications.properties located:
  > ```bash
  > Backend/src/main/resources/application.properties
  > ```
2. run the backend using
  >```bash
  >npx nx run backend:run 
  >```

### ON success

NX will serve the backend to `http://localhost:8080` and you can use this link for any requests.


