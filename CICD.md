

## What is a CI/CD

CI/CD an agile mindset and process for getting code from developer machines into the hands of users as quickly as possible with as small a failure rate as possible. The two main pieces of this "doctrine" are continuous integration and continuous deployment (or delivery). There is a lot to CI/CD but the basic principles are:
* developers work from the trunk or master branch (or as close to it as allowed) and merge code into trunk daily
* code is thoroughly tested via automated tests
* this code runs through a single pipeline that automates things like build, unit / integration test checks, and security scans and releases to production or a "staging" environment that mirrors production.
* Everything needs to be as automated as possible

Here are a few resources on CI/CD:
- https://minimumcd.org/minimumcd/
- https://martinfowler.com/articles/continuousIntegration.html
- https://www.youtube.com/watch?v=aoMfbgF2D_4 
- https://www.redhat.com/en/topics/devops/what-is-ci-cd

