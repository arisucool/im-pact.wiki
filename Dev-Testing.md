# Testing

In "im pact", we are now working to improve reliability through automated testing.
Therefore, any source codes pushed to the repository are automatically tested by CI (GitHub Actions).

However, the coverage of automated testing for the whole source code is still heavily insufficient.
Please help us improve coverage.

![CI on Docker](https://github.com/arisucool/im-pact/workflows/CI%20on%20Docker/badge.svg?branch=master)
[![codecov](https://codecov.io/gh/arisucool/im-pact/branch/master/graph/badge.svg?token=W6EDKDNFAT)](https://codecov.io/gh/arisucool/im-pact)

When you developing, we recommend you to write and run the automated testing on your local.


----


## Unit Test for Frontend

Automated testing by [Karma](https://karma-runner.github.io/latest/index.html) + [Jasmine](https://jasmine.github.io/) is available.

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


## Unit Test for Backend

Automated testing by [Jest](https://jestjs.io/) is available.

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