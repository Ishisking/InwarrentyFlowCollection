# Postman API Automation Integration with Github Actions #
This repository is a demostration for POC (proof of concept) for Integrating postman tests with github actions. The tests are written in postman and they are executed on the VM with the help of newman-reporter-htmlextra.
Github Action will trigger the project execution on every push to the main branch. You can also execute the project manually using workflow_dispatch. The Projects run on a schedule time with the help of the cron job.
The HTML report is archieved and kept in the artifact section for the team to download it. Along with that they can view the report directly from the github page : https://ishisking.github.io/InwarrentyFlowCollection/
The latest report is mailed to the team members using GMAIL : SMTP.

## About Me ##
Hi My Name is Eshan Nashine. I have 2 years of experience in Testing. My Skillset includes UI Automation with Selenium Webdriver, Cypress, Playwright, and API Testing. I use Rest Assured and Postman. you can connect with me over : (https://www.linkedin.com/in/eshan-testingforquality/)

## Testing Coverage ##
1. Happy Flow Testing
2. Negative Testing and Edge Case Testing
3. Token Testing
4. Data Driven Testing with CSV
5. Schema Validation
6. Secrets Management with GITHUB Secrets
   
## Tech Stack ##
1. Postman
2. Node.js 22v
3. Newman
4. Newman-Reporter-Htmlextra
5. Github Actions
6. Gmail SMTP
7. Github Pages
8. CSV for Data Driven Testing
9. AWS EC2 instance for self hosted github runner

## Github Pages ##
You can directly view the latest test report of the Postman test at the Github page Link : https://ishisking.github.io/InwarrentyFlowCollection/

## HTML Report ##
   The Report will be created in the newman folder
   ![Postman Report](https://github.com/Ishisking/InwarrentyFlowCollection/blob/static-content/Newman-Report.png)

## Project Structure ##
```
InwarrentyFlowCollection
├─ InWarrantyFlowCollectionNew.postman_collection.json # Collection file
├─ QA.postman_environment.json  # Environment File
└─ testdata.csv    # Test Data File     
```

## How to run the Project? ##
You can run the project on your local system for that :
1. Clone the Project on local System  https://github.com/Ishisking/InwarrentyFlowCollection.git
2. Install Node.js and NPM from https://nodejs.org/en
3. Install Newman using : npm install -g newman  
4. Install Newman-reporter-html-extra using :  npm install -g newman-reporter-htmlextra  
5. Run the Newman Command :

          ```   newman run InWarrantyFlowCollectionNew.postman_collection.json \
            -e QA.postman_environment.json \
            -d testdata.csv \
            -r cli,htmlextra \
            --reporter-htmlextra-export ./newman/index.html  ```
   
