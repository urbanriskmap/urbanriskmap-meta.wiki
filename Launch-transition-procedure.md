# Description of procedure to launch petabencana.id

## Steps
0. ~~Get new, 1-year certificates for data.petabencana.id and data-dev.petabencana.id, and install them.~~
1. ~~Create RDS snapshot from cognicity-schema, and launch new RDS instance (multi-AZ, and add CPU alerting to SNS), then adjust environment variables in ElasticBeanstalk and Lambdas and config~~ on reports EC2 instances. ~~Save new RDS password in LastPass.~~
3. ~~Clear out images s3 bucket.~~
4. ~~Double check that deployed source code for master branches points to production environment (now at petabencana.id for static content, and prod data still at data.petabencana.id).~~
5. ~~Reconfigure production CloudFront distribution to have petabencana.id as its CNAME and change certificate to petabencana.id certificate. Also review caching for prod and dev CloudFront distributions.~~
6. ~~After changes from 5 have propagated, update DNS entry for petabencana.id to point to production CloudFront distribution.~~
5. ~~Update the certificate and CloudFront distribution CNAME for (www.)petajakarta.org (redirection content).~~ 
6. Await confirmation from Tom that REM code is ready, and from Dika that she's at BPBD for REM launch and training, before proceeding with remaining steps. - deffered, old REM works against new public site for now.
7. ~~Stop the old bot process, do setup of twitter accounts, and start the new bot process.~~
8. ~~Test new bot on testing account, then once confirmed stop the bot process and update configuration (on the bot EC2 instance and in git) accordingly.~~
9. ~~Change the DNS for petajakarta.org to point to the redirection content.~~
11. ~~Matthew and Tom to monitor new bot (logs and on Twitter) and also keep an eye on database, field office to monitor @petabencana and @petajkt mentions for reports of any issues with the bot or web site.~~ 

## Tidy up steps:
1. ~~Close down ElasticBeanstalk for petajakarta.org~~ and rem.petajakarta.org and remove DNS entry for rem.petajakarta.org.
2. ~~Remove holding page petabencana.id CloudFront distribution and underlying s3 bucket.~~
3. ~~Remove ap-southeast-1 copy of (www.)petajakarta.org certificate (leaving us-east-1 copy for CloudFront), and remove static.petajakarta.org and prod.petabencana.id certificates (both in us-east-1).~~ When new REM launches, also remove its cert from ap-southeast-1.
4. ~~Take RDS snapshot of old petajakarta database and then close down the old RDS instance.~~ Ditto REM when ready.
5. ~~Remove termination protection for the old bot EC2 instance, then terminate it, taking a snapshot, and remove its DNS entry.~~
6. Migrate @petajakarta.org emails as required, set @petajakarta.org aliases in WorkMail, and update MX DNS entry to send @petajakarta.org email to @petabencana.id 
7. Protect master branches (as I go).
8. Store copies of certs, and email receipts.
9. Update translations wiki with changes to dialogue.

## Notes
* ~~Suggest that if certificate manager is not integrated with API gateway that we purchase a certificate and install on (prod) API Gateway prior to launch. For dev API Gateway we can continue to use letsencrypt provided you can wear a little downtime on dev API Gateway when I renew that certificate (every 90 days).~~ Certs purchased and installed for both.
