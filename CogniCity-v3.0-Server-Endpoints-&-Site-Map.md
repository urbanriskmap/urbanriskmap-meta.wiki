## Pages/Templates/Routes
- petabencana.id (overview map + zoom to map on user location)
- petabencana.id/jakarta (zoom map to Jakarta)
- petabencana.id/bandung (zoom map to Bandung)
- petabencana.id/surabaya (zoom map to Surabaya)
- petabencana.id/cards/OTL (HTML report card with one time link)

## API (Application Programming Interface)

#### Reports
- [get] data.petabencana.id/reports (all reports, last hour)
- [get] data.petabencana.id/reports:INSTANCE_REGION_CODE (reports by Petabencana.id Instance Region)
- [get] data.petabencana.id/reports:ID (reports by ID)

#### GRASP Cards
- [get+put] data.petabencana.id/cards/:id (validate/accept card data)
- [get+put] data.petabencana.id/cards/image/:id (validate/accept images)

#### REM
- [get] data.petabencana.id/floods

#### Floodgauges
- [get] data.petabencana.id/floodgauges

#### Infrastructure
- [get] data.petabencana.id/infrastructure/pumps
- [get] data.petabencana.id/infrastructure/floodgates
- [get] data.petabencana.id/infrastructure/waterways

#### Sensors
- smartsensors?
- rainfall gauge data?

