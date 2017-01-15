# Description of procedure to launch public petabencana.id

## Steps
0. ~~Get new, 1-year certificates for data.petabencana.id and data-dev.petabencana.id, and install them.~~
1. ~~Create RDS snapshot from cognicity-schema, and launch new RDS instance (multi-AZ, and add CPU alerting to SNS), then adjust environment variables in ElasticBeanstalk and Lambdas and config on reports EC2 instances. Save new RDS password in LastPass.~~
3. ~~Clear out images s3 bucket.~~
4. ~~Double check that deployed source code for master branches points to production environment (now at petabencana.id for static content, and prod data still at data.petabencana.id).~~
5. ~~Reconfigure production CloudFront distribution to have petabencana.id as its CNAME and change certificate to petabencana.id certificate. Also review caching for prod and dev CloudFront distributions.~~
6. ~~After changes from 5 have propagated, update DNS entry for petabencana.id to point to production CloudFront distribution.~~
5. ~~Update the certificate and CloudFront distribution CNAME for (www.)petajakarta.org (redirection content).~~ 
6. ~~Await confirmation from Tom that REM code is ready, and from Dika that she's at BPBD for REM launch and training, before proceeding with remaining steps. - deferred, old REM works against new public site for now.~~
7. ~~Stop the old bot process, do setup of twitter accounts, and start the new bot process.~~
8. ~~Test new bot on testing account, then once confirmed stop the bot process and update configuration (on the bot EC2 instance and in git) accordingly.~~
9. ~~Change the DNS for petajakarta.org to point to the redirection content.~~
11. ~~Matthew and Tom to monitor new bot (logs and on Twitter) and also keep an eye on database, field office to monitor @petabencana and @petajkt mentions for reports of any issues with the bot or web site.~~ 

## Tidy up steps:
1. ~~Close down ElasticBeanstalk for petajakarta.org~~
2. ~~Remove holding page petabencana.id CloudFront distribution and underlying s3 bucket.~~
3. ~~Remove ap-southeast-1 copy of (www.)petajakarta.org certificate (leaving us-east-1 copy for CloudFront), and remove static.petajakarta.org and prod.petabencana.id certificates (both in us-east-1).~~ When new REM launches, also remove its cert from ap-southeast-1.
4. ~~Take RDS snapshot of old petajakarta database and then close down the old RDS instance.~~
5. ~~Remove termination protection for the old bot EC2 instance, then terminate it, taking a snapshot, and remove its DNS entry.~~
6. Migrate @petajakarta.org emails as required, set @petajakarta.org aliases in WorkMail, and update MX DNS entry to send @petajakarta.org email to @petabencana.id 
7. ~~Protect master branches.~~
8. ~~Store copies of certs, and email receipts.~~
9. Update translations wiki with changes to dialogue.

# Steps to launch REM
## Steps
1. ~~Matthew to update jenkins build for prod to deploy production environment settings along with master branch to rem.petabencana.id.~~
2. ~~Matthew to set up jenkins build for dev to deploy dev environment settings along with dev branch to rem-dev.petabencana.id.~~
3. Tom to ensure any future work goes into dev branch.

## Tidy up steps
1. Matthew to lock down master branch for cognicity-rem-v3
2. Matthew to close down / adjust size of dev database after Matthew and Tom reach decision asap on this (as this has cost implications) on what to do with it.
