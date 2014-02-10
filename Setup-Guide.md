Dependencies
------------

### On OS X:

1. [Homebrew](http://brew.sh/) `ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"`
2. [Postgresql](http://www.postgresql.org/) `brew install postgresql`
3. `sudo gem install bundler`

Setup
-----

### On OS X:
Clone this repo into a local directory. Once completed open a terminal in the root of the newly cloned repo. 
run:
```
sudo bundle install
```

Open the file chromium-history/config/database.yml.defualt and copy over its contents to chromium-history/config/database.yml

run:
```
pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start
```
to start the postgresql server 

you can stop it with:
```
pg_ctl -D /usr/local/var/postgres stop -s -m fast
```

After you've started your postgres server alter the database.yml file you just created to use your mac username and password under the development section. 

Then run:
```
rake run
```

If you ran into no errors your done... WOOT

