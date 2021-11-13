Installing root certificate authority on Bluestacks is very easy, thanks to the utility tool `HD-SslCertificateTool.exe` provided in each installation.

## Locate `ca.pem` file
You must start the proxy at least once for it to generate a `ca.pem` file, located on your desktop by default.  
_Note that the tool does not automatically start the proxy when launched; you have to click the `[Start Proxy]` button at the top right to actually start it._

[[https://user-images.githubusercontent.com/25855364/141614121-0635f4a3-8ee6-4bdb-88ee-d783a085b87c.png]]

In this example, it is located at `C:\Users\fbcpck\Desktop\Priconne Exporter Files\cert\ca.pem`.

## Install the Root CA
To use the utility tool, you will need a _command prompt_ or _powershell_ in `C:\Program Files\Bluestacks` (your path may slightly differ).
  
You can either do this by:
* navigating to said directory in file explorer, `Shift + Right-Click` and select `Open PowerShell window here`, or:
* by starting `cmd` or `powershell.exe` in the run menu, and navigating to the directory manually with `cd "C:\Program Files\Bluestacks"`.

We then use the utility tool `HD-SslCertificateTool.exe` to install the certificate:

```
.\HD-SslCertificateTool.exe install "C:\Users\fbcpck\Desktop\Priconne Exporter Files\cert\ca.pem"
```

[[https://i.imgur.com/vKBtJ5a.png]]