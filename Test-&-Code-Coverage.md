_This document is intended for developers to view the Code and Test Coverage of Adventurer's Codex._

# Overview
Code and Test Coverage are important metrics to be aware of during the development life cycle. They are a fair indicator of the status of the application. It must be noted that it is not the ultimate metric, for it is not infallible.
Code coverage is a metric that describes how much of the application code is exercised when the application runs. Test coverage is a metric that describes how much of the codebase is tested.

# Steps to view Code & Test Coverage

In order to generate the coverage metrics, the code must be analyzed by running the tests. This can be done by running the following command:

`npm test`

Once the tests have been successfully run, the coverage is updated and ready to be viewed. Navigate to the following directory to view the coverage:

`/charactersheet/coverage/PhantomJS 2.1.1/lcov-report`

In this directory, there is an `index.html` file. This file contains the Code & Test coverage for the entire application.

To find the coverage for a certain file, simply navigate the directory on the webpage.

The top of the page contains percentages that display the health of the code based on four metrics; Statements, Branches, Functions, and Lines.