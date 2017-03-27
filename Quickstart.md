# Quickstart

>Please note: we recommend using your system package manager or e.g. [homebrew](https://brew.sh/) for Mac (we provide links to external web pages for clarity only)
>
>Note also that Debian/Ubuntu users will need to install the *build-essential* package, while Mac users will need to install *Command line tools* bundled with XCode.

For a simple local, development installation:

1. Install the following pre-requisites:
 - [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) 
 - [docker](https://docs.docker.com/engine/getstarted/step_one/#step-1-get-docker)
 - [docker-compose](https://docs.docker.com/compose/install/)
 - [make](https://www.gnu.org/software/make/)   
2. Clone the **ls.ext** repository ```git-clone https://github.com/digibib/ls.ext.git```
2. Set environment variables
 - Add the following line to .bash_profile ```export LSDEVMODE=dev```
 - Close and re-open terminal to make the previous step take effect(?)
 - Add the following line to /etc/hosts: ```127.0.0.1       localhost xkoha catalinker patron_client fuseki services``` 
2. Enter the ls.ext directory and make the project: ```cd ls.ext && make```
3. When the make command has executed you have built the project and can run the environment with ```make docker_compose_up```
4. To check the platform integrity, run tests with ```make test```

