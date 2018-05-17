# FAQ
## Do I need to addnode?
No no no! No more addnode!
If you were lucky to stay on the wrong chain, stop it (close wallet, stop daemon), remove all in the coin's home directory EXCEPT wallet.dat and *.conf, replace the binary (cerberus-qt or cerberusd whatever you use) and start it. It will resync to new net using DNS boot nodes. No more addnode needed, that was one of purposes of taking it over.
If you were on a wrong chain than you may need to Start your masternode as always. If you were on correct chain it usually does not require Start, but optionally you can do that to be sure
If a node was running (from the network's point of view), extra Start just pushes it to the end of payment queue. But if it does not pay for a long time, it doesn't matter - anyway Start is required.
## Blockchain sync stuck
Stop the wallet/daemon. Remove everything from node data directory EXCEPT wallet.dat and *.conf. Remove any addnode from conf file. Restart new version of wallet/daemon. It should resync to new version.