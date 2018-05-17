# FAQ

## Why to fork Cerberus?
The main point of code fork (not blockchain fork) is to take control. Old Cerberus - there is nothing wrong with it except the author has left, no control on boot nodes, no control on domain, no control on website, no control on Discord and BitcoinTalk, no control on source code.  That is what we have done now. So everyone involved/interested may continue with it.

## Do I need to addnode?
No no no! No more addnode!
If you were lucky to stay on the wrong chain, stop it (close wallet, stop daemon), remove all in the coin's home directory EXCEPT wallet.dat and *.conf, replace the binary (cerberus-qt or cerberusd whatever you use) and start it. It will resync to new net using DNS boot nodes. No more addnode needed, that was one of purposes of taking it over.
If you were on a wrong chain than you may need to Start your masternode as always. If you were on correct chain it usually does not require Start, but optionally you can do that to be sure
If a node was running (from the network's point of view), extra Start just pushes it to the end of payment queue. But if it does not pay for a long time, it doesn't matter - anyway Start is required.

## Blockchain sync stuck
Stop the wallet/daemon. Remove everything from node data directory EXCEPT wallet.dat and *.conf. Remove any addnode from conf file. Restart new version of wallet/daemon. It should resync to new version.

## I got POSE_BAN on one of my MNs after the upgrade.
In our experience, we got the same for our new masternodes when by accident we configured masternode.conf using correct collateral txes but wrong IP of other existing node. The network considered that as a fraud attempt and has banned the node for the whole payment cycle. Solution was: fix the configuration, issue new Start command and hope all will be fine. In our case the node started paying in 12 hours (payment cycle, but it was new node never yet paid) even while the explorer cached POSE_BAN for it.