## Using the Spark-Wallet App with our Lightning Network

**IMPORTANT**: If you are not a developer, then ignore the following installation instructions and simply install the Spark-Wallet node package with `npm install -g spark-wallet`.

------------

### Installation

* You should first install `nodejs` by following [this tutorial](https://nodejs.org/en/download/package-manager/).
* Then clone Spark-Wallet with `git clone https://github.com/shesek/spark-wallet.git`
* Go into the newly created directory and run `npm install` to get all needed node packages.

------------

### Configuration

* Create a new directory in your $HOME, e.g. /home/username/.spark-wallet
* Create a new file `config` in this directory with these entries:

```shell
ln-path=/home/username/.lightning
login=MyUserName:MyPassword
port=9737
```

*They will be used by spark-wallet to find your running `lightningd` and also to configure the web-app (**user/pwd** entries are for the app, not for `lightningd`)*

Now start `spark-wallet` by executing `npm start`. You will see outputs similar to this:

![outputs](https://raw.githubusercontent.com/Actinium-project/ACM-Designs/master/random/start_spark_wallet.png)

* Now you can connect with your Spark Application via [browser](http://localhost:9737/)

The username/password from `.spark-wallet/conf` are now needed to logon.

This is how the app will look like (*the payment entries will be different*)

![console spark](https://raw.githubusercontent.com/Actinium-project/ACM-Designs/master/random/spark_wallet_ui.png)

