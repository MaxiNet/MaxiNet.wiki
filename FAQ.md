* [Something does not work](#something-does-not-work)
* [My experiment hangs at "INFO:maxinet:waiting for Worker 1 to register on nameserver..."](#my-experiment-hangs-at-infomaxinetwaiting-for-worker-1-to-register-on-nameserver)
* [MaxiNet outputs the following error: "ConnectionClosedError: receiving: not enough data"](#maxinet-outputs-the-following-error-connectionclosederror-receiving-not-enough-data)
* [maxinet_plot.py creates shifted output](#maxinet_plotpy-creates-shifted-output)


***


###  Something does not work
See [Debugging-MaxiNet](Debugging-MaxiNet)

###  A ping between any two host pairs works well but using iperf i observe very low data rates

Check the MTU of your physical interfaces. In the default configuration, MaxiNet requires the network to handle Ethernet packets with at least 1600 bytes. If your network is not able to handle these packets you can instruct MaxiNet to work around this by setting `runWith1500MTU = True` in your MaxiNet config file.  
In addition you should check if your network card has TSO enabled (TCP segmentation offloading). You can check that with `ethtool -k <interface>` and disable TSO with `ethtool -K <interface> tso off`. 

### maxinet_plot.py creates shifted output

This happens when the clocks of the different workers drift apart. Sync your worker clocks via e.g. `ntpdate time1.upb.de`