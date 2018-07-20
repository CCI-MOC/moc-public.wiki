Setting up Jenkins pipeline for your OpenShift project

OpenShift Master: v3.9.0

Job of deployment pipeline:
Pipelines allow teams to automate and organize all of the activities required to deliver software changes. By rapidly providing visible feedback, teams can respond and react to failures quickly. 

What problem does Jenkins solve exactly?
At a very high level, Jenkins CI/CD, ensure the quality and functionality of the codebase as developers constantly add to it.

* listens for new Pull Requests (finished features that are awaiting testing)
* runs a couple of automated test suites on the code which now includes the work branch
* deploys the latest code changes to a QA environment for manual testing

With this guide you will be setting up four projects for your pipeline with Jenkins CI/CD integrated:

CICD - Containing our Jenkins instance
Development - For building and developing our application
Testing - For testing our application
Production - Hosting our production application
 
Navigate to:  https://openshift.massopen.cloud/

Log in to your OpenShift Container platform account

Use your OpenShift user credentials to login.
