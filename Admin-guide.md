### Updating configuration

    $ cd ~/src/reddit/r2
    $ nano development.update
    $ make ini
    $ sudo reddit-restart

Override `example.ini` settings in `development.update`. Changes to section `[live_config]` can be applied with `reddit-flush` rather than `reddit-restart`.

### Updating/refreshing CSS and static assets

For production environments where `uncompressedJS = false`

    $ cd ~/src/reddit/r2
    $ ./refresh-css.sh

### Set the default subs

    $ cd ~/src/reddit/r2
    $ paster shell run.ini
    # paste the following, hit enter:
    from r2.models import *
    srs = [Subreddit._by_name(n) for n in ("pics", "videos", "science", "technology")]
    LocalizedDefaultSubreddits.set_global_srs(srs)
    LocalizedFeaturedSubreddits.set_global_srs([Subreddit._by_name('pics')])
    exit()

### Use a custom domain

Rather than accessing the site/app at https://reddit.local you can use your own domain. Change the configuration values for `domain` and `oauth_domain` in the main configuration file, `src/reddit/r2/development.update`. You should also update your SSL certificate accordingly, see the next section.

### Certbot/LetsEncrypt SSL Certificates

    $ sudo add-apt-repository ppa:certbot/certbot
    $ sudo apt-get update
    $ sudo apt-get install certbot
    $ sudo certbot certonly --manual --preferred-challenges dns -d you.net -d www.you.net -d m.you.net -d oauth.you.net
    $ sudo usermod -aG ssl-cert reddit
    $ sudo usermod -aG ssl-cert irc
    $ sudo chown -h reddit:ssl-cert /etc/letsencrypt/live/you.net/privkey.pem
    $ sudo chmod g+r /etc/letsencrypt/live/you.net/privkey.pem

Re-configure your services for your new cert:

    /etc/nginx/sites-available/reddit-ssl
    /etc/reddit/.lounge/config.js
    /unrealircd/conf/unrealircd.conf

Renew your cert every 90 days:

    $ sudo certbot renew
