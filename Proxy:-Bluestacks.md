Like root certificate installation, setting the proxy for a Bluestacks instance is very straightforward, thanks to the utility tool provided on every installation: `HD-ConfigHttpProxy.exe`.

## Identifying the proper network
With Bluestacks, it is very likely that you are running both Bluestacks and the proxy server in the same machine, therefore it does not really matter: just pick any of the IP Addresses listed on the top-left side of the tool and it should work.

[[https://i.imgur.com/j5Sq3X1.png]]


## Setting the proxy
To use the utility tool, you will need a _command prompt_ or _powershell_ in `C:\Program Files\Bluestacks` (your path may slightly differ).
  
You can either do this by navigating to said directory in file explorer, `Shift + Right-Click` and select `Open PowerShell window here`.  
Or by starting `cmd` or `powershell.exe` in the run menu, and navigating to the directory manually with `cd "C:\Program Files\Bluestacks"`.

We then use the utility tool `HD-ConfigHttpProxy.exe` to set the proxy server Bluestacks should use:

```
.\HD-ConfigHttpProxy.exe set 192.168.56.1 8080
```

[[https://i.imgur.com/gIA0vir.png]]

Note that Bluestacks must be running when executing the command, and will need to be restarted after.