There's only a few got-chas with PetaPoco the solution; nothing anybody should be too concerned with.

## IDE

We develop and build locally using VS 2015. If you don't own VS 2015 there's the free [community edition](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx) which is available for download. 

## Additional developer machine software 

To run all the integration tests, the development machine needs to have the following software installed

* Microsoft SQL Server 2014 Express [download](https://www.microsoft.com/en-au/download/details.aspx?id=42299), as it's used to attached the integration test db and only express support the attach feature (I know - sigh).
* We use docker for MySQL and PostgreSQL. The docker toolbox for windows is a free [download](https://www.docker.com/docker-toolbox). In the PetaPoco solution there's the folder `PetaPoco.Tests.Docker` which has all docker scripts a developer will need. The typical scripts used after install are `DockerStartVm.sh` to start the vm, if not already running, then `ExecuteDockerComposeUP.sh` to load the two docker engines. Once running, both MySQL and PostgreSQL integration tests will run. _First time docker users, run kitematic at least once to set up the docker environment correctly._

## Running unit tests

Out of the box, unit tests can be run by using the built-in VS test runner. For developers who use the popular R# software a xunit runner is available as a plugin. See the R# [gallery](https://resharper-plugins.jetbrains.com/packages?q=xunit+test) for more information.

## Additional information

See the [appveyor.yml](https://github.com/CollaboratingPlatypus/PetaPoco/blob/master/appveyor.yml) build file for other handy build tips.