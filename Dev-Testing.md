# Testing


----


## Unit test for Frontend

### On local (with your Chrome browser):

Requirements: Google Chrome and [dependencies of Puppeteer](https://github.com/puppeteer/puppeteer/blob/main/docs/troubleshooting.md)

```
$ npm run test:client
```

### On docker (with headless Chromium browser in the container):

```
$ sudo docker-compose up -d
$ sudo docker-compose exec app npm run test:client
```


----


## Unit test for Backend

### On local:

```
$ npm run test:server -- -- -- --watchAll
```

### On docker:

```
$ sudo docker-compose up -d
$ sudo docker-compose exec app npm run test:server -- -- -- --watchAll
```

(NOTE: `--` passes the following arguments to `npm` of root -> `lerna` -> `npm` of server)


----


## Unit Test for Actions and Tweet Filter

Please refer to [Development of Actions](Dev-Actions) or [Development of Tweet Filters](Dev-TweetFilters).


----


[Home](Home)