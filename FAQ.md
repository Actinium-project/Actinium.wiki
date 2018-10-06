**Q:** **My mobile wallet won't sync!**

**A:** As mobile wallets are dependent of remote full nodes it is either a connection problem or your wallet got stuck at some of the blocks and is currently waiting for one of the available full nodes to deliver the next block. There are two options to solve this problem: go to *Settings* and select the *Sync chain* option to **resync the whole chain**, or close your mobile app completely (not only the window but the process itself). Then open the app again and let it sync.

**Q:** **The Wallet installation on my Mac says it needs 20GB but I don't have that much!**

**A:** Our blockchain is not of that size and the message is a bit misleading. It only means that it could grow up to 20GB (and beyond), but not now. However, there is a separate variant of the same version 0.18.0.0 for macOS users that has a different installation message. [Download it from here](https://mega.nz/#!3HJDFCZR!rKhruQiX4wn5YoE6iJwH25gw3oyyyUsJDs_spcYPnMo) and (re)install.

**Q:** **My node is crashing during sync. Help!**

**A:** Please, download the [bootstrap.bat](https://mega.nz/#!zexH2SYa!v-WH_hbSiclpbDhJHKqo3oBnKkj9WAG44KfqjlriBlk) that contains the *linearized version* of our blockchain and place it into your Actinium folder. *Take care of deleting all previous blockchain contents from it*. Keep only wallet.dat (but make a **backup** of it first!). Then start your wallet and let it unpack bootstrap.dat and sync with the network. It will take a few minutes to complete.

----

**Q:** **I want to create my own bootstrap.dat!**

**A:** No problem. Just follow the tutorial regarding the *linearize* script from [here](https://github.com/Actinium-project/Actinium/tree/master/contrib/linearize). You will need a [Python Script interpreter](https://www.python.org/) to execute it.