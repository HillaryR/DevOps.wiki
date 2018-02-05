Hi Everyone !!
Welcome to the DevOps wiki!

Devops is the new in thing the Technology,where Developers work closely with the Operations teams with an Objective of creating a fast,quick,deploy able small bits of software also known micro-services into production with minimal to Zero interruption on the Business functionality
This is a document that will provide my understanding of the Deployment Workflow Process.

1. Rule one is the Devops culture.

The rule of thumb is you build it, you own it.This is to encourage ownership and maintain quality.

2.Testing.
The developer/Ops team should have a well defined measurable way to tell an issue. It is recommended to have
a. Unit tests and or 
b. An automated test on the business golden path
Other Tests like Functional Tests/Regression test/End to End test and User Acceptance Test can be considered to be part of the solution.

3.Everything Scripted.
Ability to start from zero and stop with all functioning well.Both the infrastructure and the applications should be scripted for ease of rebuilding when and if need be.

4.Rollback Capability:

Their are several deployment strategies that can be taken to ensure this can be achieved.Below are the known deployment patterns.
a.Blue-green Deployments
b.Canary Deployments
c.Rolling Deployments
d.Feature based deployments


5.Monitoring/Logging and Tracing Capability

Instrumentation is key for any micro services as this enables one to identify an event logs with critical,warning ,informational,error logs to assist in alienating an issue and get the root cause.

 
