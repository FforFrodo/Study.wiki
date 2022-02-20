### **Continuous Integration / Continuous Deployment**
**CI/CD** bridges the gaps between Development and Operations activities in teams by enforcing Automation in Building, Testing, and Deployment of applications.
CI/CD services compile the **incremental code changes** made by developers then link and package them into software deliverables. 
**Automated tests** verify the functionality and automated deployment services deliver them to the end users.
The aim is to increase early defect discovery, increase productivity/efficiency, and **enable faster release cycles**.
The process contrasts with traditional methods where a collection of software updates were integrated into one large batch before deploying to the newer version.
Modern day DevOps practises involve Continuous development, Continuous Testing, Continuous Integration, Continuous Deployment, Continuous Monitoring of software applications throughout its Development Life Cycle.


### **CI/CD Pipeline & Github**
A Pipeline involves a **Git Remote Repository** where code is pushed to by Developers working in collaboration with each other, and with the Requirements from the Product owner or directly from the customer.
**Git branching** for feature/bugs tickets are worked on individually and **Pull requests** initiated when the branch is deemed finished, which is then reviewed by the rest of the team before being authorised to **merge to the Master/Main branch**.
The codebase in the Repo is then tested for functionality (Jenkins unit tests), **with successful builds labelled as a stable release**, with previous versions saved to allow for rollbacks in the case of disaster recovery.
The branches can each be automatically tested by Jenkins, and automatically deployed if the tests are passed.

### **Endocode Project**
The Terraform config deployed resources to GCP for setting up a company's infrastructure. Including; Billing accounts, User accounts, Departments folder structure, Dev/Stage/Prod environments with GCP projects, a VPC network infrastructure with Public and Private subnets, Service accounts for activating API services & permissions for each service.
The development of this project involved strenuous testing at each iteration, with stable version releases and rollbacks to previous versions if/when modules became incompatible or depreciated.


### **Automated Testing / Deployment: Jenkins**
### **Gitlab**