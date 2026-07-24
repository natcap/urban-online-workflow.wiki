Urban Online VM Hosting Info

## Current set up:
1. Manually create a linux VM in google cloud
* Debian-12-bookworm, 256GB disk, 
* HTTP/S traffic on
* E2 series, custom 4vCPU, 8GB memory (I think)
* Persistent disk
* Ports
  * 80, 443, 8000, 9000
  * TODO: Are ports 8000 and 9000 still needed to be given new endpoint design?
  * TODO: Currently we allow external egress to allow certbot to download a file for authentication handshake purposes. Does this need to stay open when renewing?
2. Install Docker onto the VM
* https://docs.docker.com/engine/install/debian/#install-using-the-repository
* Need docker compose
* Docker will require a root user and need to be called with sudo. To manage docker as a non-root user, add user to a docker group.
* https://docs.docker.com/engine/install/linux-postinstall/
3. Make sure there’s not a default nginx process running on the VM
* Take nginx server offline: systemctl stop nginx
4. Clone the repository
* Git clone https://github.com/natcap/urban-online-workflow.git
* I think cloning over https should be fine, we just can’t push any updates
* Add the .env file to the frontend/ 
* From repository directory run docker compose up –build
5. Set up certbot SSL cert.
* Make sure urban-online-workflow/certbot/[conf/ & www/] exist.
* Static IP and domain name should be set up for the VM.
* To get a new certificate for the domain (use --dry-run for testing):
```
docker compose run --rm certbot certonly --webroot --webroot-path /var/www/certbot/ -d urbanonline.naturalcapitalproject.org
```

## Reset / Restart of VM script:
Use “reset” button from cloud console, that should automatically trigger the following script
There’s a script attached to the VM that will run on startup. The script is:
```
#! /bin/bash
echo "" >> startup-script-log.log
echo $(date +"%Y-%m-%d_%H-%M-%S") >> startup-script-log.log
echo "change directory" >> startup-script-log.log
cd /home/ddenu/urban-online-workflow
echo "git status" >> startup-script-log.log
sudo -u ddenu git status >> startup-script-log.log 2>&1
echo "git checkout ." >> startup-script-log.log
sudo -u ddenu git checkout . >> startup-script-log.log 2>&1
echo "git fetch" >> startup-script-log.log
sudo -u ddenu git fetch upstream develop >> startup-script-log.log 2>&1
echo "git checkout upstream" >> startup-script-log.log
sudo -u ddenu git checkout upstream/develop >> startup-script-log.log 2>&1
echo "stop nginx service" >> startup-script-log.log 2>&1
systemctl stop nginx
echo "docker compose down" >> startup-script-log.log 2>&1
docker compose down --remove-orphans
echo "docker prune images" >> startup-script-log.log 2>&1
docker image prune -af
echo "docker compose up" >> startup-script-log.log 2>&1
docker compose --profile prod up --remove-orphans --force-recreate --build
```
* To re-run the script manually when SSH’d in call sudo google_metadata_script_runner startup
* To look at the log of the start script when SSH’d in call sudo journalctl -u google-startup-scripts.service 

## Certbot renewal process
* The scripts/renew-cert.sh script is run as a cron job on the 15th of every month. If the website shows that the certificate expired, try just restarting the VM because the certificate was probably renewed, but the new one not loaded, or something like that. Currently a log is being saved in ddenu/renew-cert.log.
* Command for renewing cert. Use --dry-run flag when testing.
  * NOTE: things get tricky if the cert has already expired, because the urban online server is set up to redirect over https, which doesn’t work with an expired cert! SO, one sure fire way around this is to comment out everything in the nginx.conf file related to SSL and all other servers besides http / 80. 
  * BUT, I think just commenting out all SSL related things in the https / 443 server block should also work. Remember to do a docker compose up –build so the config changes take place.
  * ALSO, since we are redirecting to https / 443, I needed to put the location /.well-known/acme-challenge/ block in the 443 server block too.
  * `docker compose run --rm certbot certonly --force-renew --webroot --webroot-path /var/www/certbot/ -d urbanonline.naturalcapitalproject.org`
  * Simulate certbot challenge for testing



## Backup plan for VM and DB:

We could put the .env file in a private GH bucket and pull it down. Or use Secrets Manager in GCP.

VM instance machine image backup
~12 GB at $0.05 / GB per month = ~$0.60 / month
