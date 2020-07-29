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