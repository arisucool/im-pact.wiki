# 開発者用スタートガイド / Start Guide for Developers

This is a start guide for development of "im pact" itself or actions and tweet filters. 

Or, do you want to just use? It's easy, please see the [Start Guide for Users](Help-StartGuide).

## 0. Install requirements on PC

* [Node.js](https://nodejs.org/) v14 (LTS)

* [Docker Desktop](https://www.docker.com/products/docker-desktop) with Docker Compose

* [Visual Studio Code](https://code.visualstudio.com/)

## 1. Fork our repository

Firstly, please fork our repository using "Fork" button at the top right of this page.
After that, the forked repository will be appeared as repository of yours.

## 2. Clone your repository
```
$ git clone git@github.com:YOUR-USER-NAME/im-pact.git
$ cd im-pact/
```

## 3. Install dependencies on Local
```
$ npm install
```
NOTE: The development environment runs inside a Docker Compose container. However, Installation of dependencies is required also to your local as follows, to enable autocomplete, formatting, and Linter in the editor (Visual Studio Code).

## 4. Launch development environment using Docker Compose
```
$ sudo docker-compose up -d
$ sudo docker-compose up --build app
```
NOTE: You need to execute the above two commands of above in succesion. The first command will be launch the app, included PostgreSQL database server, and others. The seconds command will be launch the app with logging.

## 5. Open web browser on Local

Open web browser (We recommend using Google Chrome), and navigate to `http://localhost:4200/`

## 6. #TODO




----


[Home](Home)