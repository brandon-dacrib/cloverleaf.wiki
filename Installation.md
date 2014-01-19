# How to install cloverleaf
1. Install the needed packages.
```shell
sudo apt-get install mpg123 lame wget libxml2 libxslt libavahi-compat-libdnssd-dev
```

2. Grab the source.
```
git clone https://github.com/brandon-dacrib/cloverleaf.git
```

3. Install the needed rubygems.
```
gem install bundle
cd cloverleaf/app/bundle
bundle install
```

4. Edit your cloverleaf.conf (more information on the configuration page)
```

5. Have fun.
```
cd cloverleaf/app/
ruby app.rb
```
NOTE: cloverleaf requires ruby 2.x. I recommend using [rvm](https://rvm.io/) to install that if your OS doesn't come with a package. 

# Dependencies 