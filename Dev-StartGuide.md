# 開発者用スタートガイド / Start Guide for Developers

## 0. Install Requirements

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

## 3. Install dependencies on PC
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




----


[Home](Home)