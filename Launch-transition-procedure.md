# Description of procedure to launch petabencana.id

## Steps
1. Create RDS snapshot from cognicity-schema, and launch new RDS instance, then adjust environment variables in ElasticBeanstalk and Lambdas. Save new RDS password in LastPass. 
2. Clear out images s3 bucket.
3. Reconfigure production CloudFront distribution to have petabencana.id as its CNAME and change certificate to petabencana.id certificate.
4. After changes from 3 have propagated, update DNS entry for petabencana.id to point to production CloudFront distribution.
5. Update the certificate and CloudFront distribution CNAME for (www.)petajakarta.org (redirection content).
6. Stop the old bot process, swap @petabencana and @petajkt, and start the new bot process.
7. Test new bot on testing account, then once confirmed stop the bot process and update configuration (on the bot EC2 instance and in git) accordingly.
8. Change the DNS for petajakarta.org to point to the redirection content.
10. Redirect rem.petajakarta.org—actual process depends on type of redirection if any TBD. May need to defer this until post-launch.
11. Matthew and Tom to monitor new bot (logs and on Twitter) and also keep an eye on database, field office to monitor @petabencana and @petajkt mentions for reports of any issues with the bot or web site. 

## Tidy up steps:
1. Close down ElasticBeanstalk for petajakarta.org.
2. Remove holding page petabencana.id CloudFront distribution and underlying s3 bucket.
3. Remove ap-southeast-1 copy of (www.)petajakarta.org certificate (leaving us-east-1 copy for CloudFront), and remove static.petajakarta.org and prod.petabencana.id certificates (both in us-east-1).
4. Take RDS snapshot of old databases and then close down those old RDS instances.
5. Remove termination protection for the old bot EC2 instance, then terminate it, and remove its DNS entry.
6. Migrate @petajakarta.org emails as required, set @petajakarta.org aliases in WorkMail, and update MX DNS entry to send @petajakarta.org email to @petabencana.id 

## Notes
* Suggest that if certificate manager is not integrated with API gateway that we purchase a certificate and install on (prod) API Gateway prior to launch. For dev API Gateway we can continue to use letsencrypt provided you can wear a little downtime on dev API Gateway when I renew that certificate (every 90 days).
