Follow these instructions to get Alaveteli running locally on an OS X machine.

**Note:** This guide is currently incomplete. Please help by posting issues to the [alaveteli-dev Google group](https://groups.google.com/group/alaveteli-dev) or by submitting pull requests.

# Known issues

## Fatal errors

when running `elinks` command:

    Error from  -eval 'set document.codepage.assume = "utf-8"' -dump-charset utf-8 -force-html -dump /path/to/tempfile:
commonlib/rblib/external_command.rb:107:in `exec': Bad file descriptor -  (Errno::EBADF)

## Warnings

### Missing installation instructions

* unrtf
* wdg-html-validator

        WARNING: HTML validation script /usr/bin/validate not found

# Homebrew

    /usr/bin/ruby -e "$(curl -fsSL https://raw.github.com/gist/323731)"
    brew install catdoc elinks gnuplot gs imagemagick libmagic libyaml links mutt poppler tnef wkhtmltopdf wv xapian

## Install `memcached`

    brew install memcached
    mkdir -p ~/Library/LaunchAgents
    cp /usr/local/Cellar/memcached/1.4.6/com.danga.memcached.plist ~/Library/LaunchAgents/
    launchctl load -w ~/Library/LaunchAgents/com.danga.memcached.plist

## Install `postgresql`

    brew install postgresql
    initdb /usr/local/var/postgres
    mkdir -p ~/Library/LaunchAgents
    cp /usr/local/Cellar/postgresql/9.0.4/org.postgresql.postgres.plist ~/Library/LaunchAgents/
    launchctl load -w ~/Library/LaunchAgents/org.postgresql.postgres.plist

# Ruby

## Install `rvm`

The following assumes you are using the Bash shell.

    bash < <(curl -s https://rvm.beginrescueend.com/install/rvm)
    echo 'export CC=gcc-4.2' >> .bash_profile
    echo '[[ -s "$HOME/.rvm/scripts/rvm" ]] && . "$HOME/.rvm/scripts/rvm"' >> .bash_profile
    source .bash_profile
    rvm install 1.8.7
    rvm system ; rvm gemset export system.gems ; rvm 1.8.7 ; rvm gemset import system
    rvm install 1.9.2
    rvm use 1.9.2 --default

## Install `mahoro` and `pg` with flags

Rubygems must be downgraded to 1.6.2 to avoid deprecation warnings.

    rvm 1.8.7
    gem update --system 1.6.2
    gem install mahoro -- --with-ldflags="-L/usr/local/Cellar/libmagic/5.04/lib" --with-cppflags="-I/usr/local/Cellar/libmagic/5.04/include"
    env ARCHFLAGS="-arch x86_64" gem install pg

# Alaveteli

The following is mostly from [INSTALL.md](https://github.com/sebbacon/alaveteli/blob/develop/doc/INSTALL.md).

## Configure database

    echo "CREATE DATABASE foi_development encoding = 'UTF8';
    CREATE DATABASE foi_test encoding = 'UTF8';
    CREATE USER foi WITH CREATEUSER;
    ALTER USER foi WITH PASSWORD 'foi';
    ALTER USER foi WITH CREATEDB;
    GRANT ALL PRIVILEGES ON DATABASE foi_development TO foi;
    GRANT ALL PRIVILEGES ON DATABASE foi_test TO foi;       
    ALTER DATABASE foi_development OWNER TO foi;
    ALTER DATABASE foi_test OWNER TO foi;" | psql -h localhost template1

## Clone Alaveteli

We don't want to vendor Rails, as it causes problems locally.

**Note:** Due to Markdown bugs, the first `sed` command does not display properly. It should read:

<tt>sed -i~ 's/\\&#91;submodule "vendor\/rails"\\&#93;//' .git/config</tt>

    git clone https://github.com/sebbacon/alaveteli.git
    git submodule init
    sed -i~ 's/\[submodule "vendor\/rails"\]//' .git/config
    sed -i~ 's/url = git:\/\/github.com\/rails\/rails.git//' .git/config
    git submodule update

## Configure Alaveteli

    cp -f config/general.yml-example config/general.yml
    cp -f config/memcached.yml-example config/memcached.yml
    cp -f config/database.yml-example config/database.yml
    sed -i~ 's/<username>/foi/' config/database.yml
    sed -i~ 's/<password>/foi/' config/database.yml
    sed -i~ 's/  port: 5432//' config/database.yml
    sed -i~ 's/ # PostgreSQL 8.1 pretty please//' config/database.yml

## Bundler

Installing `xapian-full` may take several minutes.

    rvm 1.8.7
    gem install bundler
    bundle
    bundle exec rake db:create:all
    bundle exec rake db:migrate
    bundle exec rake db:test:prepare
