# A test drive with AWS Lambda functions using serverless platform

(optional) install python if planning to run python based scripts on serverless platform

     sudo apt install python-pip

Install awscli program:

     sudo apt install awscli

Configure awscli:

     aws configure

Install npm using apt:

    sudo apt install npm

Install serverless using npm:

     sudo npm install -g serverless

Once the installation is done, run the following command to allow access to currently logged in user

     sudo chown -R $USER:$(id -gn $USER) /home/linbutu/.config

Verify the command by entering serverless and see that it displays help screen with allowed commands:

```
linbutu@linbutu-VirtualBox:~$ serverless

Commands
* You can run commands with "serverless" or the shortcut "sls"
* Pass "--verbose" to this command to get in-depth plugin info
* Pass "--no-color" to disable CLI colors
* Pass "--help" after any <command> for contextual help

Framework
* Documentation: https://serverless.com/framework/docs/

config ........................ Configure Serverless
config credentials ............ Configures a new provider profile for the Serverless Framework
create ........................ Create new Serverless service
deploy ........................ Deploy a Serverless service
deploy function ............... Deploy a single function from the service
deploy list ................... List deployed version of your Serverless Service
deploy list functions ......... List all the deployed functions and their versions
info .......................... Display information about the service
install ....................... Install a Serverless service from GitHub or a plugin from the Serverless registry
invoke ........................ Invoke a deployed function
invoke local .................. Invoke function locally
logs .......................... Output the logs of a deployed function
metrics ....................... Show metrics for a specific function
package ....................... Packages a Serverless service
plugin ........................ Plugin management for Serverless
plugin install ................ Install and add a plugin to your service
plugin uninstall .............. Uninstall and remove a plugin from your service
plugin list ................... Lists all available plugins
plugin search ................. Search for plugins
print ......................... Print your compiled and resolved config file
remove ........................ Remove Serverless service and all resources
rollback ...................... Rollback the Serverless service to a specific deployment
rollback function ............. Rollback the function to the previous version
slstats ....................... Enable or disable stats

Platform (Beta)
* The Serverless Platform is currently in experimental beta. Follow the docs below to get started.
* Documentation: https://serverless.com/platform/docs/

login ......................... Login or sign up for the Serverless Platform
logout ........................ Logout from the Serverless Platform

Plugins
AwsConfigCredentials, Config, Create, Deploy, Info, Install, Invoke, Login, Logout, Logs, Metrics, Package, Plugin, PluginInstall, PluginList, PluginSearch, PluginUninstall, Print, Remove, Rollback, SlStats
linbutu@linbutu-VirtualBox:~$ 
```


Create a new template:

     serverless create -t <template_name>

template_name has to be one of the templates supported by AWS (can be listed by entering a non valid template name in the 'template_name' field!)

For example:

     serverless create -t aws-nodejs
```
linbutu@linbutu-VirtualBox:~/work/aws/serverless$ serverless create -t aws-nodejs
Serverless: Generating boilerplate...
 _______                             __
|   _   .-----.----.--.--.-----.----|  .-----.-----.-----.
|   |___|  -__|   _|  |  |  -__|   _|  |  -__|__ --|__ --|
|____   |_____|__|  \___/|_____|__| |__|_____|_____|_____|
|   |   |             The Serverless Application Framework
|       |                           serverless.com, v1.31.0
 -------'

Serverless: Successfully generated boilerplate for template: "aws-nodejs"
Serverless: NOTE: Please update the "service" property in serverless.yml with your service name
linbutu@linbutu-VirtualBox:~/work/aws/serverless$ 
```

This creates two files in the current workign folder: 'serverless.yml' and 'handler.js'.

Update service name, enable events (for example, http etc.) in the serverless.yml file.

This is sample content inside serverless.yml file:
```
service: lambda-testb

provider:
  name: aws
  runtime: nodejs8.10

functions:
  hello:
    handler: handler.hello
    events:
      - http:
          path: users/create
          method: get
  test:
    handler: handler.test
    events:
      - http:
          path: op1/generate
          method: get
  op1:
    handler: handler.op1

    events:
      - http:
          path: op1/create
          method: get
```
This has a service with three functions - hello, test, op1.

Note: We can have only service per one serverless.yml file. So, to create another server, create another serverless configuration (in another folder).

Also, update 'handler.js' file with following content:

```
'use strict';

module.exports.hello = async (event, context) => {
  return {
    statusCode: 200,
    body: JSON.stringify({
      message: 'Go Serverless v1.0! Your function executed successfully!',
      input: event,
    }),
  };
};

module.exports.test = async (event, context) => {
  return {
    statusCode: 200,
    body: JSON.stringify({
      message: 'TEST function executed successfully!',
      input: event,
    }),
  };
};

module.exports.op1 = async (event, context) => {
  return {
    statusCode: 200,
    body: JSON.stringify({
      message: 'OP1 function executed successfully!',
      input: event,
    }),
  };
};

```
Now, execute the following command to deploy to AWS Serverless platform:

     serverless deploy

Console output:
```
linbutu@linbutu-VirtualBox:~/work/aws/serverless$ serverless deploy
Serverless: Packaging service...
Serverless: Excluding development dependencies...
Serverless: Creating Stack...
Serverless: Checking Stack create progress...
.....
Serverless: Stack create finished...
Serverless: Uploading CloudFormation file to S3...
Serverless: Uploading artifacts...
Serverless: Uploading service .zip file to S3 (1.76 KB)...
Serverless: Validating template...
Serverless: Updating Stack...
Serverless: Checking Stack update progress...
........................................................................
Serverless: Stack update finished...
Service Information
service: lambda-testb
stage: dev
region: us-east-1
stack: lambda-testb-dev
api keys:
  None
endpoints:
  GET - https://8p8at2z9u7.execute-api.us-east-1.amazonaws.com/dev/users/create
  GET - https://8p8at2z9u7.execute-api.us-east-1.amazonaws.com/dev/op1/generate
  GET - https://8p8at2z9u7.execute-api.us-east-1.amazonaws.com/dev/op1/create
functions:
  hello: lambda-testb-dev-hello
  test: lambda-testb-dev-test
  op1: lambda-testb-dev-op1
linbutu@linbutu-VirtualBox:~/work/aws/serverless$ 
```
These endpoints can be tested in a browser. Alternatively, AWS console's API Gateway can be used to test.
***
**IMPORTANT** AWS CloudFormation uses S3 to upload the files for the stack creation. It is important to remember to delete these S3 buckets.

To delete the stacks created, we have to delete them from AWS CloudFormation page, not from the API Gateway page.

***

To create a template for java:

     serverless create -t aws-java-maven

This creates maven java project along with 'serverless.yml' file, in which we have to update the service name, for example like "my-aws-java-service".

Now, update the code as needed and then create package using:

     mvn package

Now, run the following command:

     serverless deploy

Then we can test it in AWS console (Lambda functions).

## FAQ

Q: How to test the serverless function via URL? 

The default sample project created does expose the event for the REST endpoint. This needs to be enabled for the specific function by editing the file serverless.yml:

For example, to enable HTTP GET operation for the function op1 via .../op1/create URI:
```
         events:
           - http:
               path: op1/create
               method: get
````