## Steps to add a new Instance Region

### Database (update RDS via EC2)
1) Insert new instance region parameters to cognicity-schema database table `cognicity.instance_regions` (preferably release this as a new schema version)
2) Make sure that permissions of existing PROD database are correct, as per https://gist.github.com/matthewberryman/7689766b5f94a5499d8c
3) Create an RDS snapshot
4) Create a local database dump using pg_dump
5) Pull the updated cognicity-schema to EC2 instance
6) Edit cognicity-schema/build/upgrade.sh `PGHOST` parameter with the PROD database server 
7) Verify that the EC2 instance has a working .pgpass file and that this contains entries for databases named `cognicity`, `new_cognicity` and `old_cognicity`
8) Drop any previous upgrade database copies: `DROP DATABASE cognicity_old;`
9) Stop the reporting processes with active database connections (cognicity-reports, cognicity-reports-telegram, cognicity-notification-service)
10) Run build/upgrade.sh
11) Re-verify table permissions of the new `cognicity` database
12) Verify that the server route API path gives the correct schema version
13) Re-start the reporting processes on the EC2 instance
14) Optionally drop database `cognicity_old` once happy with the new version

### Server & Chatbots
1) Update cognicity-server src/config.js `REGION_CODES` parameter
2) Update bots
    
    (a) Telegram: add new instance to `instance_regions` variable in cognicity-reports-telegram (or cognicity-reports-telegram-lambda) and deploy/restart.

    (b) Twitter (PowerTrack): update `config.gnip.areaTags` and `config.gnip.rules` in cognicity-reports-powertrack/powertrack-config.js with new instance region, and deploy. Note that for large areas, PowerTrack rules require bounding box to not be larger than 25 miles across, so the area may need to be split into multiple smaller bounding boxes.

    (c) Twitter (Replies): update `instance_regions` variable in cognicity-reports-twitter-lambda

    (d) Twitter (DM Chatbot): Doesn't currently support multiple cities (hard coded for Broward, Florida)

    (e) Facebook (Chatbot): update `instance_regions` variable in cognicity-reports-facebook

### Front-end Web Client
1) Insert new instance region parameters (Name, region code, SW and NE coordinates) to cognicity-cards and riskmap - deployment variable files.