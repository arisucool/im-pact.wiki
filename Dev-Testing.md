# Testing

In "im pact", we have begun to work on improving reliability through automated testing.
Therefore, any source codes pushed to the repository are automatically tested by CI (GitHub Actions).

However, the coverage of automated testing for the whole source code is still heavily insufficient.
Please help us improve coverage.

[![CI on Docker](https://github.com/arisucool/im-pact/workflows/CI%20on%20Docker/badge.svg?branch=master)](https://github.com/arisucool/im-pact/actions?query=workflow%3A%22CI+on+Docker%22+branch%3Amaster)
[![codecov](https://codecov.io/gh/arisucool/im-pact/branch/master/graph/badge.svg?token=W6EDKDNFAT)](https://codecov.io/gh/arisucool/im-pact)
[![Maintainability](https://api.codeclimate.com/v1/badges/be4188f146b43b5ebe9f/maintainability)](https://codeclimate.com/github/arisucool/im-pact/maintainability)

When you developing, we recommend you to write and run the automated testing on your local.


----


## Unit Test for Backend (a.k.a. 'server')

Automated testing by [Jest](https://jestjs.io/) is available.

### On Local

```
$ npm run test:server -- -- -- --watchAll
```

### On Docker

```
$ sudo docker-compose up -d
$ sudo docker-compose exec app npm run test:server -- -- -- --watchAll
```

(NOTE: `--` passes the following arguments to `npm` of root -> `lerna` -> `npm` of server)


----


## Unit Test for Frontend (a.k.a. 'client')

Automated testing by [Karma](https://karma-runner.github.io/latest/index.html) + [Jasmine](https://jestjs.io/) is available.
(This combination is experimental for now. It may be replaced to Jest in the future.)

### On Local (with your Chrome browser)

#TODO
<!--Requirements: Google Chrome and [dependencies of Puppeteer](https://github.com/puppeteer/puppeteer/blob/main/docs/troubleshooting.md)-->

<!--```
$ npm run test:client
```-->

### On Docker (with headless Chromium browser in the container)

```
$ sudo docker-compose up -d
$ sudo docker-compose exec app npm run test:client
```


----


## Unit Test for Actions and Tweet Filter

Please refer to [Development of Actions](Dev-Actions) or [Development of Tweet Filters](Dev-TweetFilters).


----


[Home](Home)