# Installation and Setup of the Development Environment

Flixpicks is written with React.js on the frontend and Vapor (a swift web framework) on the backend. It uses NPM and the Swift Package Manager (SPM) to import different libraries.

**NOTE** Because much of this project is written in swift it is recommended that you have MacOS for developing. You may also use linux. The following instructions will assume you are on MacOS.

## Tools
To set up this project you will need the following tools

* Homebrew 
  * Get homebrew by installing [https://brew.sh/](https://brew.sh/)
* Git and a Github account
  * Install git by using the `$ brew install git` command in terminal
  * You might also want/need to have ssh keys set up on your GitHub account follow the instructions [here](https://help.github.com/articles/connecting-to-github-with-ssh/) to set it up
* The latest version of Node and NPM
  * Install node by using the `$ brew install node` command in terminal
* Swift 3.1 and the swift package manager
  * Install and Verify you have swift by following the instructions at the top of [this](https://docs.vapor.codes/2.0/getting-started/install-on-macos/) page
* The Vapor Toolbox
  * Install and Verify you have vapor by following the instructions at the bottom of [this](https://docs.vapor.codes/2.0/getting-started/install-on-macos/) page

## Getting the Project
To get the project open up terminal and move to the desired directory. (**NOTE** Its recommended to have a `/develop` directory right under your home directory to keep the project. This allows for easy access later.) Next, run the following git command to clone the directory.

`$ git clone https://github.com/Flixpicks/Flixpicks.git`

## Building the Project
The first to building the project is getting the node modules for the react project go into the project directory and then go into the `/client` directory. Once there run `$ npm install` to install the node modules. After this go back to the project directory and run `$ vapor build`. this will build the Vapor project.

## Running the Project
To run the project you will need one more tool, a npm package called [Concurrently](https://github.com/kimmobrunfeldt/concurrently). This package allows us to run two programs at the same time. To install it simply run `$ npm install -g concurrently`.

Finally, to run the actual application simply run `$ vapor run start`. 

This will start up development server for the React.js web app and an instance of the api server. This server will automatically recompile and load when files in the React app are changed and connect the react development server to the api sever via proxy during development. If changes are made to the Vapor files the project will need to rebuilt and run. 

## XCode
Swift code may be written in XCode to allow for code completion and easier building, running and debugging of the project. Simply follow the instructions [here](https://docs.vapor.codes/2.0/getting-started/xcode/) to generate the XCode project.