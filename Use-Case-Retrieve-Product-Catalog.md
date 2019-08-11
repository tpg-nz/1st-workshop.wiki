# Use Case Overview and Construction

***

## Overview
The company called MyCompany Ltd. needs to expose their products catalog to customers. That products stored in a backend database and need to be available for consumption by mobile and web apps through a Restful-API.

***

## Construction
Follow the steps below to have your laptop configured:
1. Install choco using the following in your command line (run as administrator):
`@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"`

2. Upgrade your choco with the following command in the command line:
`choco upgrade chocolatey`

3. Install the JDK using command line:
`choco install jdk8`

4. Install mavend using command line:
`choco install maven`

5. Install nodejs using command line:
`choco install nodejs`

6. Install Azure CLI with command line:
`choco install azure-cli`

7. Install Azure Functions Core Tools:
`choco install azure-functions-core-tools`

8. Choco install IntelliJ Idea Community:
`choco install intellijidea-community`

9. Check IF the environment variable `JAVA_HOME `is configured

10. Open the command line

11. Create the application API directory called workshop:
`       cd /`

       `mkdir workshop`

	`cd workshop`

12. Create the applications with azure-functions maven archetype (run command as administrator or sudo):

	Windows Power shell:
`	mvn archetype:generate ``
    `"-DarchetypeGroupId=com.microsoft.azure" ``
    `"-DarchetypeArtifactId=azure-functions-archetype"`
	
	Windows cmd:
`	mvn archetype:generate ^`
	`"-DarchetypeGroupId=com.microsoft.azure" ^`
	`"-DarchetypeArtifactId=azure-functions-archetype"`	
		
	12.1. When executing the maven archetype insert the following values:
* Define value for property 'groupId' (should match expression '[A-Za-z0-9_\-\.]+'): co.nz.mycompany
* Define value for property 'artifactId' (should match expression '[A-Za-z0-9_\-\.]+'): mycompany-api
* Define value for property 'version' 1.0-SNAPSHOT : <ENTER>
* Define value for property 'package': co.nz.mycompany
* Define value for property 'appName' mycompany-api-20170927220323382:
* Define value for property 'appRegion' westus: :
* Define value for property 'resourceGroup' java-functions-group: :
* Confirm properties configuration: Y
	
13. Get into the app directory and start the IDE:

* `SET PATH=%PATH%;C:\Program Files (x86)\JetBrains\IntelliJ IDEA Community Edition 2019.2\bin`
* `cd mycompany-api`
* `idea64.exe pom.xml`
Wait for IntelliJ to start (it takes a little while)

You should see that in your IDE after loading the dependencies:
![Figure 01](https://github.com/tpg-nz/1st-workshop/blob/master/image01.png)

14. Configure the keyboard map to Eclipse pressing CTRL+ALT+S, then set as the following image:
![Figure 03](https://github.com/tpg-nz/1st-workshop/blob/master/image03.png)

15. Create a new package called "co.nz.company.model" where you will insert the business model class for Product.

16. Create a new package called "co.nz.company.api", then move the Function.java into it (mouse click then drag and refactor).

17. Inside the package you have created "co.nz.company.model", create a class file named Product.java, then copy the content from https://github.com/tpg-nz/1st-workshop/blob/master/Product.java.

18. Open up the Function.java and then select the class name on line 10 (mouse double click), then press ALT+SHIFT+R, rename to "ProductFunction", then copy the content from https://github.com/tpg-nz/1st-workshop/blob/master/ProductFunction.java

19. Enable the extensions bundles (a set of predefined extension packages), to do so open the _host.json_ file and update its contents to match the following code:

`{`
    `"version": "2.0",`
    `"extensionBundle": {`
        `"id": "Microsoft.Azure.Functions.ExtensionBundle",`
        `"version": "[1.*, 2.0.0)"`
    `}`
`}`

20. Include the Jackson maven dependency in the end of <dependencies> section in the pom.xml file (about line 80):

`<dependency>`
    `<groupId>com.fasterxml.jackson.core</groupId>`
    `<artifactId>jackson-core</artifactId>`
    `<version>2.10.0.pr1</version>`
`</dependency>`
`<dependency>`
    `<groupId>com.fasterxml.jackson.core</groupId>`
    `<artifactId>jackson-databind</artifactId>`
    `<version>2.9.9.3</version>`
`</dependency>`

After pasting that code in pom.xml, press CTRL+SHIFT+F to format and save the file.

21. Open the IntelliJ terminal (Windows cmd) and run the commands:

`mvn -Dmaven.test.skip=true clean package `

`mvn azure-functions:run`

22. Run your web browser and insert the following URL http://localhost:7071/api/Products, you should see: 
![Figure 04](https://github.com/tpg-nz/1st-workshop/blob/master/image04.png)

***

## Deployment (only if you have an Azure account)
To deploy the app into Azure Functions in the cloud follow the steps:
1. Execute: `az login`
2. Run: `mvn azure-functions:deploy`
   
   When finished you will see the output:
 
* [INFO] Trying to deploy artifact to mycompany-api-20190808192639863...
* [INFO] Successfully deployed the artifact to https://mycompany-api-20190808192639863.azurewebsites.net
* [INFO] Successfully deployed the function app at **https://mycompany-api-20190808192639863.azurewebsites.net**

The bold URL above is your base URL to call your API.

3. Calling the API remotely in your browser (also can use CURL for that): open the browser and set the following URL: 
https://mycompany-api-20190808192639863.azurewebsites.net/api/Products
the result should look like the picture: ![Figure 05](https://github.com/tpg-nz/1st-workshop/blob/master/image05.png)
