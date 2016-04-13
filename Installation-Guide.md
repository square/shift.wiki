This guide is designed to get you up and running on your local development machine as quickly as possible.

### Dependencies
* **Ruby**: Use version 2.0 or later. Installation guides found [here](https://www.ruby-lang.org/en/documentation/installation/)
* **Go**: Use version 1.4 or later. Installation guides found [here](https://golang.org/doc/install)
* **MySQL**: Use version 5.4 or later. Installation guides found [here](https://dev.mysql.com/downloads/installer/)
* **Percona Toolkit**: Use version 2.2 or later Installation guides found [here](https://www.percona.com/software/mysql-tools/percona-toolkit)

### Applying the pt-online-schema-change patch
```
curl -k https://raw.githubusercontent.com/square/shift/master/ptosc-patch/0001-ptosc-square-changes.patch | patch `which pt-online-schema-change`
```

### Startup the rails server
1. clone the repo and install gems
```
git clone https://github.com/square/shift.git
cd shift/ui
gem install bundler
bundle install
```
2. Edit config/database.yml to include your database's connection details
3. Create the database and seed it with some data
```
bundle exec rake db:setup
```
4. Start the rails server
```
bundle exec rails server
```
5. navigate to 127.0.0.1:3000 in your browser

### Startup the go runner
```
# get it and install dependencies
go get -v github.com/square/shift/...

cd $GOPATH/src/github.com/square/shift/runner
# Edit config/* as necessary

# start the runner
go run main.go -logtostderr
```