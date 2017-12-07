## Steps to add a new Instance Region

### Server & Chatbots
1) Insert new instance region parameters to cognicity-schema database table `cognicity.instance_regions`
2) Update cognicity-server src/config.js `REGION_CODES` parameter
3) Update bots
    
    (a) Telegram: add new instance to `instance_regions` variable in cognicity-reports-telegram (or cognicity-reports-telegram-lambda) and deploy/restart.

    (b) Twitter (PowerTrack): update `config.gnip.areaTags` and `config.gnip.rules` in cognicity-reports-powertrack/powertrack-config.js with new instance region, and deploy.

### Front-end Web Client