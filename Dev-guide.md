### Locally mounting VM or server files

    $ sudo apt-get install sshfs
    $ mkdir ~/vm
    $ sshfs reddit@reddit.local:/home/reddit/src/reddit ~/vm
    # optionally unmount it later with:
    $ fusermount -u ~/vm

### Logging

    $ sudo tail -f /var/log/syslog
    > g.log.warning("hello log")

### Profiling

Set `profile_directory` in `development.update` to an absolute path and create the directory first. cProfile results can be [viewed with pstats](https://web.archive.org/web/20180706112510/http://stefaanlippens.net/python_profiling_with_pstats_interactive_mode/).

### Memory by process

    ps aux  | awk '{print $6/1024 " MB\t\t" $11}'  | sort -n

### Installation profiles

#### app

    $ sudo INSTALL_PROFILE=app ./install/reddit.sh

installs the web and application tiers, including: nginx, haproxy, gunicorn, mcrouter, memcached (for stalecaches), and r2. no cron jobs or app services run.

app server(s) development.update configuration:

    main_db =      reddit,   remote-ip, *,    *,    *,    *,    *
    cassandra_seeds = remote-ip:9160
    lockcaches = remote-ip:11211
    permacache_memcaches = remote-ip:11211
    stalecaches = 127.0.0.1:11211
    hardcache_memcaches = remote-ip:11211
    amqp_host = remote-ip:5672
    activity_endpoint = remote-ip:9002
    geoip_location = http://remote-ip:5000
    solr_search_host = remote-ip
    solr_doc_host = remote-ip
    solr_subreddit_search_host = remote-ip
    solr_subreddit_doc_host = remote-ip
    # ensure these settings match the backend:
    # precompute_limit, precompute_limit_hot, hot_period_seconds, hot_max_links_per_subreddit 

app server(s) misc. configuration:

* `/etc/mcrouter/global.conf` set your remote memcached server ip(s) in `servers`
* `/etc/haproxy/haproxy.cfg` for `backend media` set `server nginx remote-ip:9000 maxconn 20`
* `/etc/haproxy/haproxy.cfg` for `backend pixel` set `server nginx remote-ip:8082 maxconn 20`

ensure backend server(s) development.update configuration:

    cassandra_seeds = remote-interface-ip:9160
    amqp_host = remote-interface-ip:5672
    activity_endpoint = remote-interface-ip:9002
    geoip_location = http://remote-interface-ip:5000

ensure backend server(s) misc. configuration:

* firewalls: open ports 5000/geoip, 5432/postgres, 5672/amqp/rabbitmq, 8082/pixel/click, 8983/solr, 9000/media, 9002/activity, 9160/cassandra, 11211/memcached as needed for trusted ips
* /etc/postgresql/9.3/main/postgresql.conf `listen_addresses = '*'` to listen on all interfaces
* /etc/cassandra/cassandra.yaml
  * `- seeds: "remote-interface-ip"`
  * `listen_address: remote-interface-ip`
  * `rpc_address: 0.0.0.0` to listen on all interfaces
* /etc/memcached.conf omit `-l` to listen on all interfaces
* /etc/init/reddit-activity.conf `--bind remote-interface-ip:9002`
* /etc/gunicorn.d/geoip.conf `--bind=remote-interface-ip:5000`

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

### SSL upgrade, for improved "Suggest Title" compatibility

#### Upgrade curl

Ubuntu 14 comes with curl 7.35.0. Upgrade it for improved SSL compatibility, particularly for "suggest title" and other remote fetching.

    $ sudo apt-get remove curl libcurl3
    $ sudo apt-get install build-essential
    # substitute version from https://curl.haxx.se/download.html
    $ wget https://curl.haxx.se/download/curl-7.65.1.tar.bz2
    $ tar -xvjf curl-7.65.1.tar.bz2
    $ cd curl-7.65.1
    $ ./configure --prefix=/usr
    $ make
    $ sudo make install
    $ sudo ldconfig
    $ curl --version
    $ cd ..
    $ rm -rf curl-7.65.1*

#### Upgrade python

Ubuntu 14 LTS provides python 2.7.6 but it's upgradable to at least 2.7.16 which modernizes SSL support.

WARNING: this currently breaks Cython dependencies in reddit PPAs/repos, so `install-reddit.sh` will fail with this upgrade in place. Don't upgrade until you have completed installation.

    $ sudo add-apt-repository ppa:jonathonf/python-2.7
    $ sudo apt-get update
    $ sudo apt-get install python2.7
    $ python --version

#### Rebuild reddit open source

    $ sudo apt-get install python-dev libxml2-dev libxslt1-dev zlib1g-dev
    $ cd ~/src/reddit/r2
    $ sudo reddit-stop
    $ python setup.py build
    $ sudo python setup.py develop
    $ make clean
    $ make build/mangle-buildstamp
    $ make -j $(nproc)
    $ sudo reddit-start
    $ sudo reddit-flush
