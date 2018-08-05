**Q:** **My node is crashing during sync. Help!**

**A:** Please, download the [bootstrap.bat](https://mega.nz/#!zexH2SYa!v-WH_hbSiclpbDhJHKqo3oBnKkj9WAG44KfqjlriBlk) that contains the *linearized version* of our blockchain and place it into your Actinium folder. *Take care of deleting all previous blockchain contents from it*. Keep only wallet.dat (but make a **backup** of it first!). Then start your wallet and let it unpack bootstrap.dat and sync with the network. It will take a few minutes to complete.

----

**Q:** **I want to create my own bootstrap.dat!**

**A:** No problem. Just follow the tutorial regarding the *linearize* script from [here](https://github.com/Actinium-project/Actinium/tree/master/contrib/linearize). You will need a [Python Script interpreter](https://www.python.org/) to execute it.