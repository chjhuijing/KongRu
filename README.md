# How to startup Kong_Test

Kong_Test is Kong Manage Service automation case.

## Prerequisites

### step 1 - Install Docker

Install the latest version of Docker
Download link: https://www.docker.com/products/docker-desktop/

### step 2 - Install NodeJs

Install the nodejs, `the LTS Version: 20+`.

Download link: https://nodejs.org/en/download/

### step 3 - npm install

```shell
$ cd C:\Kong\kong_test\Kong_Test (use your actually folder path)
# Run command to install the dependencies in the local node_modules folder.
$ npm install
```

If run `npm install` fails, try to run with `npm install --force` again

### step 4 - Run test case via Test Runner

```shell
npx cypress open
```

Then, you can run specific test case via different browser.

### step - 5 Run test via headless

```shell
npx cypress run
```
Then you can review report `./cypress/reports`
