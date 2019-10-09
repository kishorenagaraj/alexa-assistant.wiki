**Note: Having no experience in AWS/nodejs, I have only hacked my way to find a solution for the nodejs6.10 run time issue. This may not be the right way to do it.**

Following all the instructions from tartanguru is a pre-requisite before attempting to solve this issue.
Below are the instructions to solve the issue:
1. Modify the cloudformation template using "view in designer" button.
2. when the template YAML/JSON appears, search for nodejs6.10 and replace it with nodejs8.10.
3. save it as s3 template, copy the url, exit the designer and apply the template with the new url.
4. Open Cloudformation-> AlexaAssitant -> Resources -> AlexaSkillFunction
5. Scroll down to find Function Code section, in the drop down select, upload a zip file, choose runtime as Node.js8.10
6. Download the zip file from the below link:
https://alexaassistantcode.s3-eu-west-1.amazonaws.com/index_1.2.zip
7.Upload this file.
8. Click on save in the top right corner of the page.
