### *Continuous Integration / Continuous Deployment*

* **CI/CD** bridges the gaps between Development and Operations activities in teams by enforcing Automation in Building, Testing, and Deployment of applications.

* CI/CD services compile the **incremental code changes** made by developers then links and packages them into software deliverables.
 
* **Automated tests** verify the functionality and automated deployment services deliver them to the end users.

* The aim is to increase early defect discovery, increase productivity/efficiency, and **enable faster release cycles**.

* The process contrasts with traditional methods where a collection of software updates were integrated into one large batch before deploying to the newer version.

* Modern day DevOps practises involve Continuous development, Continuous Testing, Continuous Integration, Continuous Deployment, Continuous Monitoring of software applications throughout its Development Life Cycle.


### *CI/CD Pipeline & Github / Gitlab / Jenkins*

* A Pipeline involves a **Git Remote Repository** where code is pushed to by Developers working in collaboration with each other, and with the Requirements from the Product owner or directly from the customer.

* **Git branching** for feature/bugs tickets are worked on individually and **Pull requests** initiated when the branch is deemed finished, which is then reviewed by the rest of the team before being authorised to **merge to the Master/Main branch**.

* The codebase in the Repo is then tested for functionality via unit tests in the pipeline, **with successful builds labelled as a stable release**, and therewith previous versions are saved to allow for rollbacks in the case of disaster recovery.

* The branches can each be automatically tested by Jenkins or similar CI/CD tools, and automatically deployed if the tests are passed.

### *Endocode Project*

* The Terraform config deployed resources to GCP for setting up a company's infrastructure. 
* Including; 
--- * Billing accounts, 
--- * User accounts, 
--- * Folder structure, 
--- * Dev/Stage/Prod environments with GCP service projects, 
--- * a VPC network infrastructure with Public and Private subnets, 
--- * Service accounts for activating API services & permissions for each service.

* The development of this project involved strenuous testing at each iteration, with stable version releases and rollbacks to previous versions if/when modules became incompatible or depreciated.

### *CGI Test Automation Project*

The GitlabCI pipeline template ran security scanning modules as jobs in the testing pipeline, which was then referenced in new pipelines as a module in itself for each sub project in other repos.

Tools used:
* Linting tools for scanning code syntax and if variables adhere to 
* Whitesource for checking if modules and dependencies included are up to date, while flagging critical vulnerabilities.
* SonarQube for running unit tests.
* Trivy for scanning the Docker images and Docker containers  for any further vulnerabilities.

### *CGI Grafana Monitoring Project*

The CI/CD pipeline for this project was composed of;
* Terraform config for deploying: 
------ * a Docker container to Azure Container Registry, 
------ * a multiple node Kubernetes cluster to Azure Kubernetes Service
* A Makefile for Kubectl commands for running, testing and deleting resources
* Grafana was then installed in a container and a dashboard created for monitoring project inputs
* Github Actions was used for building the pipeline script for fully automated integrations / deployments and testing
