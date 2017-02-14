## Software Development for 2016/2017 Deployment

### CogniCity v3.0 Modules for PetaBencana.id Deployment
|Module|Prod Ready?|Configured for Prod?|Master branch up to date?|Translation complete?|v3.0 Release?|
|------|-----------|--------------------|-------------------------|---------------------|-------------|
|PetaBencana.id|No|Yes|No|No|Yes|No|
|Cognicity-Server-v3|Yes|Yes|Yes|N/A|No|
|CogniCity-Schema|Yes|Yes|Yes|N/A|No|
|CogniCity-Reports|Yes|Yes|Yes|N/A|No|
|CogniCity-Reports-Powertrack|Yes|Yes|Yes|Yes|No|
|CogniCity-Reports-Detik|Yes|Yes|Yes|N/A|No|
|CogniCity-Grasp|Yes|Yes|Yes|Yes|No|
|CogniCity-Reports-Lambda (Qlue)|Yes|Yes|Yes|N/A|No|
|CogniCity-Reports-Telegram|Yes|Yes|Yes|Yes|No|
|CogniCity-Server-Lambda (cards)|Yes|Yes|No|N/A|No|
|Image-lambda|Yes|Yes|Yes|N/A|No|
|CogniCity-REM-v3|No|No|Yes|No|No|


### 1 Architecture Overview
CogniCity is divided into the following components:
- Server: https://github.com/urbanriskmap/cognicity-server
- Reports: https://github.com/urbanriskmap/cognicity-reports
- Schema: https://github.com/urbanriskmap/cognicity-schema 

Reference for CogniCity v2.0: https://www.youtube.com/watch?v=O7VDjjeEdN8

### 2 PetaBencana.id
PetaBencana.id (Risk Map) will launch two instances of CogniCity in the following cities: Jakarta and Surabaya, with the possibility of a third city, Bandung, also being operational. Front-end web files for PetaBencana.id (web files for each of the instances will be found at): https://github.com/urbanriskmap/petabencana.id 

### 3 Risk Evaluation Matrix (REM) Jakarta
In addition to publicly available PetaBencana.id, the project will provide the Emergency Management Agency (BPBD DKI Jakarta) with a “Risk Evaluation Matrix” (REM) to assess incoming resident reports and produce a real-time flood map. The REM runs its own server instance:
- Server: https://github.com/urbanriskmap/cognicity-rem-server
- Web files: https://github.com/urbanriskmap/cognicity-rem-web

### 4 Report Cards / GRASP
The key new feature of CogniCity v3.0 will be the development of report cards, enabling resident users to submit flood reports in web-space. Reports will be accessed via one-time-links sent to users via social messaging. This functionality will require significant changes to the reports and server modules, and the addition of HTML cards to front-end web resources. Development for this work can be found in the [cognicity-grasp repository](https://github.com/urbanriskmap/cognicity-grasp).

### 5 Collaboration for Development
- Top-level ideas/project tracking through GitHub ["projects"](https://github.com/urbanriskmap/urbanriskmap-meta/projects) in the urbanriskmap-meta repository
- Top-level documentation through GitHub ["wiki"](https://github.com/urbanriskmap/urbanriskmap-meta/wiki) in the urbariskmap-meta repository
- Specific software development, requests, discussion, issues etc. should go in the relevant repository (Reports, Server...)

### 6 Development Tasks Overview
1. Changes to REM
   * Add a "clear-all" flooded affected areas button to REM
   * Set a default timeout value for flood affected areas
2. Examine use of MassiveJS to support Postgres interactions
   * Reports module
   * Server module
   * REM server module
3. Developing new Report Card / GRASP infrastructure
   * Design web-based report card interface
   * Integrate report cards with Reports module (PowerTrack/Twitter)
   * Integrate report card data input via Server module
   * Support for images in report cards
   * Prototype other social messaging interfaces for report cards
4. Design and build map UI/UX for instances (Jakarta, Surabaya etc.)
5. Integrate media and outreach efforts and design outputs with web content
  * New Twitter map cards
  * New Twitter video cards
  * Video integration on website
6. Update API Documentation for endpoints
7. Collaborate with PDC to ensure CAP API working
8. Create a space for code documentation
9. Design and build PetaBencana.id home page 
 