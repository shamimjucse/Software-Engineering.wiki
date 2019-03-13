****
****

# Continuous Integration Tools

We are going to discuss here the continuous integration tools that are used for software development with some of their advantages and disadvantages::

## • JENKINS

Jenkins is perhaps one of the most well-known continuous integration tools on the market. The java based program offers many functions that not only help with the CI, but also with continuous development.
#### Advantages:: 
 1) It is a tool written in JAVA. Hence it can be portable to almost all major platforms.
2) It has more than 1000 plug-in to make the work easier.
3) JENKINS is an open source tool with much support from its community.
 4) In this tool cloud hosting is possible.
5) And most amazingly it is free.
6) Has control over GUI, or command line commands.
7) Also supports continuous delivery and continuous development.
8) Easy installation procedure.
#### Disadvantages::
1) Configuration is a bit confusing.
2) UI design isn’t very intuitive.
3) Error messages are not very clear about what went wrong.
4) JENKINS does not support micro-services well.

## • BAMBOO

The company Atlassian, which now also offers a file hosting service called Bitbucket, has offered the Bamboo continuous integration tool since 2007. Beyond assisting developers with integration, Bamboo also offers features for deployment and release management. The tool boasts an easy-to-use web interface.

i. Java-based
ii. Platform independent
iii. Easy integration with other Atlassian products
iv. Plenty of add-ons
v. Possible to run several tests simultaneously
vi. Communication via web interface and REST-API
vii. Free for open source projects, non-profit organizations, and school classes
viii. Otherwise costs a one-time fee of £7-£85,000 depending on the number of servers required

#### Advantages :
1. Deep developer tools integrations
2. Built-in deployment support
3. Powerful build agent management
4. Automated merging
5. Built-in Git branching and workflows
6. Enterprise support and resources


#### Disadvantages :
1. No concept of inherited project structure.
2. Alien nomenclature
3. No passing of properties
4. No concept of build promotion

## • GitLab CI


GitLab CI is an integral part of the open-source Rails project GitLab, which was brought to light by the company GitLab inc. It is hosted on GitLab.com, a free hosted service and it provides detailed git repository management with features like access control, issue tracking, code reviews and much more.

GitLab CI integrates seamlessly with GitLab and it can easily hook projects using the GitLab API. GitLab runners that process builds are written in Go language and can run on Windows, Linux, OSX, FreeBSD, and Docker.

The official Go runner can run multiple jobs concurrently and has inbuilt Docker support. Gitlab CI comes with both the open-source GitLab Community Edition and with the GitLab Enterprise Edition.

#### Advantages :
1. Simple to Use
2. Easy
3. Fast
4. Economical and Secure

#### Disadvantages :
1. Pipeline UI is too simple
2.Pipeline progress doesn’t update asynchronously in UI
3. Slack notifications on build/pipeline events are not informative enough


## • GitLab

Gitlab was written in Ruby by Dmitriy Zaporozhets. Gitlab reports show that it has more than 1000 open source contributors and it is used by more than 100,000 organizations including NASA, Alibaba, CERN, IBM, EA, Sony, Ericsson, Intel, Lockheed Martin etc.
**GitLab has everything that GitHub has, and giving teams increased control over their repositories.**

#### Advantages ::
 1)This tool provides a simple and intuitive platform for the control of source 
    code.
 2)Very easy to install.
 3)Has all major features of GitHub
 4)Integration with GitHub makes it efficient for developing a software.
 5)Protected branches, this new way of keeping code safe allows only specific 
   people to push, force push or delete in a branch.

#### Disadvantages ::
  1)The on boarding process for new collaborators can be somewhat 
   intimidating.
 2)Difficult to resolve if project is sometimes destroyed.
 3)Monitoring is not well documented.

## • Travis CI

Travis CI is one of the oldest hosted solutions out there and it has won the trust of many people. Although it’s mostly known for the hosted solution, it offers the on-premise version too in a form of enterprise package.

#### Advantages:: 
 1) It integrates very well with GitHub, Bitbucket, or a private Git repository.
 2)  Everything is presented in a very clear and intuitive interface.
 3) It is very simple to configure a range of environment versions.

#### Disadvantages ::
1) The build matrices can be difficult to set up in the travis.yaml file.
2) Build queues can be long sometimes, since the open source offering has 
    limited infrastructure. 
3) Builds are limited to various versions of OS X and Ubuntu.

****
****