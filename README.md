# Postman API Automation Integration with Github Actions #

This repository is a demostration for POC (proof of concept) for Integrating postman tests with github actions. The tests are written in postman and they are executed on the VM with the help of newman-reporter-htmlextra.
Github Action will trigger the project execution on every push to the main branch. You can also execute the project manually using workflow_dispatch. The Projects run on a schedule time with the help of the cron job.
The HTML report is archieved and kept in the artifact section for the team to download it. Along with that they can view the report directly from the github page : https://ishisking.github.io/InwarrentyFlowCollection/
The latest report is mailed to the team members using GMAIL : SMTP.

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
