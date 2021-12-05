Bluestacks 5 does not come with `HD-ConfigHttpProxy.exe` like Bluestacks 4.  
Fortunately, it's still relatively easy with `HD-adb.exe`.

## Identifying the proper network
With Bluestacks, it is very likely that you are running both Bluestacks and the proxy server in the same machine, therefore it does not really matter: just pick any of the IP Addresses listed on the top-left side of the tool and it should work.

[[https://i.imgur.com/j5Sq3X1.png]]


## Setting the proxy
To use the utility tool, you will need a _command prompt_ in `C:\Program Files\Bluestacks_nxt` (your path may slightly differ).

You can either do this by:
* navigating to said directory in file explorer, `Shift + Right-Click` and select `Open PowerShell window here`, or
* hitting `Win+R` key and run `cmd` in it, and navigate to the directory with `cd "C:\Program Files\Bluestacks_nxt"`

We then use the utility tool `HD-Adb.exe` to set the proxy server Bluestacks should use:

```
.\HD-Adb.exe connect 127.0.0.1:<port>

.\HD-adb shell settings put global http_proxy 192.168.56.1:8080
```


Credits to [@edliu2](https://github.com/edliu2) for finding this out!