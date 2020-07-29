### Production configuration

reddit open source

- your `development.update` settings should look like:
  - debug = false
  - uncompressedJS = false
  - domain = yourdomain.com
  - oauth_domain = yourdomain.com`
  - db_pass = not the default! set a new password in postgres, then copy it to here and `/etc/cron.d/reddit`
  - Change the `[secrets]` section
- Use the gunicorn application server not paster:
  - edit `/etc/init/reddit-paster.conf`, comment out the `paster serve` line and uncomment the gunicorn line
  - set `workers` in `development.update` and uncomment `max_requests` and `timeout`
  - run `$ sudo service reddit-paster restart`
- Change the password for installer created users `reddit` and `automoderator` (their default password is 'password')

OS

- Ensure swap space is configured, check `$ free -h`
- Make sure you OS file limits are high, want > 1024 for `$ ulimit -Hn` and `$ ulimit -Sn`
- Configure fail2ban
- Configure the firewall, need at least ports 22 and 443 open
- If you want email, install something like postfix and enable `reddit-job-email` in `/etc/cron.d/reddit`
- Make backups by adding a cron job for `scripts/saidit-backup.sh`