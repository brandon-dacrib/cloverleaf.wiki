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
cd ../
```

 4. Create your database
```
ruby modules/create-db.rb
```

 5. Have fun.
```
ruby app.rb
```


# Dependencies 
NOTE: cloverleaf requires ruby 2.x. I recommend using rvm to install that if your OS doesn't come with a package.