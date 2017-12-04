This repository provides an example of a multi branch build pipelines in Jenkins, this is "Self building" in that the code for the pipeline is specified in the same repository (in the Jenkinsfile) as the code it builds into a deployable artefact. The build pipeline performs the following steps:

1. Checks a SSDT project out of GitHub
2. Creates a DACPAC using msbuild from the SSDT project
3. Finally it deploys the DACPAC to a SQL Server instance

A more detailed overview of how to use this repo can be found in this blog post:

https://chrisadkin.io/2017/08/31/jenkins-multi-branch-pipeline-builds-using-docker-containers-and-sql-server/