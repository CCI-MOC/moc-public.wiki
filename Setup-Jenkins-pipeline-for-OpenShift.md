###  Setting up Jenkins pipeline for your OpenShift project

**OpenShift Master**: v3.9.0

**Job of deployment pipeline:**
Pipelines allow teams to automate and organize all of the activities required to deliver software changes. By rapidly providing visible feedback, teams can respond and react to failures quickly. 

**What problem does Jenkins solve exactly?**
At a very high level, Jenkins CI/CD, ensure the quality and functionality of the codebase as developers constantly add to it.

* listens for new Pull Requests (finished features that are awaiting testing)
* runs a couple of automated test suites on the code which now includes the work branch
* deploys the latest code changes to a QA environment for manual testing

With this guide you will be setting up four projects for your pipeline with Jenkins CI/CD integrated

**CICD** - Containing our Jenkins instance

**Development** - For building and developing our application

**Testing** - For testing our application

**Production** - Hosting our production application
 
### 1. Navigate to:  https://openshift.massopen.cloud/

Log in to your OpenShift Container platform account

Use your OpenShift user credentials to login.

Make sure you have OpenShift Command Line Tools and login
Get Started with the CLI

### 2. Run script (Python)
[jenkins-openshift-pipeline.py](https://github.com/jadedh/jenkins-openshift-pipeline/blob/master/jenkins-openshift-pipeline.py)
make it executable and execute script

What the setup script does...

1. Create projects for your OpenShift account
2. Add Role-Based Access Control. Allow individual projects to interact with each other
3. Add service accounts. Adds ability to pull images from the development project
4. Deploy Jenkins
5. Create Jenkins pipeline. Stages can be customized to fits with the projects needs

### 3. Deploy your applications 
(on the following projects: development, testing, production)

via console or CLI

### 4. Run pipeline deployment

	`$ oc project cicd`
	`$ oc start-build pipeline -n cicd `

Helpful Links:
[Create Your Own Build Pipelines with OpenShift 3.3](https://www.youtube.com/watch?v=07-Xx73y3zA)