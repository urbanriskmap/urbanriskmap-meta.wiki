## Steps to add a new Instance Region

### Server & Chatbots
1) Insert new instance region parameters to cognicity-schema database table `cognicity.instance_regions`
2) Update cognicity-server src/config.js `REGION_CODES` parameter
3) Update bots
    
    (a) Telegram: add new instance to `instance_regions` variable in cognicity-reports-telegram (or cognicity-reports-telegram-lambda) and deploy/restart.

    (b) Twitter (PowerTrack): update `config.gnip.areaTags` and `config.gnip.rules` in cognicity-reports-powertrack/powertrack-config.js with new instance region, and deploy. Note that for large areas, PowerTrack rules require bounding box to not be larger than 25 miles across, so the area may need to be split into multiple smaller bounding boxes.

    (c) Twitter (Replies): update `instance_regions` variable in cognicity-reports-twitter-lambda

    (d) Twitter (DM Chatbot): Doesn't currently support multiple cities (hard coded for Broward, Florida)

    (e) Facebook (Chatbot): update `instance_regions` variable in cognicity-reports-facebook

### Front-end Web Client
1) Insert new instance region parameters to cognicity-cards - deployment variable file.
2) Insert new instance region parameters to riskmap - deployment variable file