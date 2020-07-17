[![Build Status](https://travis-ci.org/findologic/findologic-api.svg?branch=master)](https://travis-ci.org/findologic/findologic-api)
[![Maintainability](https://api.codeclimate.com/v1/badges/b7efba0a8475fc2095cc/maintainability)](https://codeclimate.com/github/findologic/findologic-api/maintainability)
[![codecov](https://codecov.io/gh/findologic/findologic-api/branch/master/graph/badge.svg)](https://codecov.io/gh/findologic/findologic-api)
[![Packagist](https://img.shields.io/packagist/v/findologic/findologic-api.svg)](https://packagist.org/packages/findologic/findologic-api)

## Introduction
Welcome to Wiki for this repo!

The goal of this library is to create easy-to-use library for anyone who might need one. This fully object oriented library is a wrapper for the FINDOLOGIC API. This means you can easily send requests with a **Client** which will send your **Requests** and mapping them to **Response** objects.

Here are some handy features: 

* **[Alivetest requests](Alivetest%20Requests)** - Are automatically sent for all requests where it is required (Search and Navigation). You no longer need to think about sending alivetests.
* **[Parameter handling](Request-Parameters-%7C-Setters-and-Adders)** and validation. We are using [Valitron](https://github.com/vlucas/valitron) for validating parameter and configuration values.
* **[Request objects](Request%20objects)** allow easy setting of query parameters.
* **[Response objects](Response%20objects)** allow easy access to response data.
* And many many more cool features!

Miss a key feature in this list? Feel free to create an issue or a PR if you find anything that is worth improving!

## Installation

**Requirements**

* PHP >= 5.6
* [Composer](https://getcomposer.org/)

If you have composer installed, you simply can run `composer require findologic/findologic-api` to get the latest version.

## Getting Started

Read about sending and parsing requests in [Getting Started](Getting%20Started).