In Bluestacks 5.9, the user and system certificate store are separate.  
The previous method that worked in [[Bluestacks ≤5.7|Cert:-Bluestacks-≤5.7]] no longer works, as the system certificate store just resets itself once you added the certificate and reboot to unroot the instance.

It's still possible to add a root CA, but it's a bit more convoluted.

## Pre-requisites
- A root CA certificate – use PCR Exporter to generate one
- [VirtualBox][3]
- [Ubuntu][4]

## Steps

### 1. Obtaining hashed certificate name
* Basically just the first line returned by the following command, and add `.0` as its file extension:  
  `openssl x509 -subject_hash_old -in mycert.pem`

* If you do not have `openssl` available, you can try to use an [Web OpenSSL][5].

<details><summary>Alternatively: With Root Certificate Manager and BSTweaker</summary>

#### Pre-requisites
- A root CA certificate – use PCR Exporter to generate one
- [BSTweaker][1]
- [Root Certificate Manager.apk][2]

#### Steps

1. Root Bluestacks 5
    1. Enable ADB in BS5 settings page, reboot
    2. Shutdown BS5, hit `Unlock` button in BSTweaker to root the device
    3. Boot BS5, hit `Patch` button in BSTweaker, and hit `Install SuperSU`
2. Put your root ca certificate file into the device
    1. Open `System Apps > Media Manager`
    2. Hit `Import From Windows` and select your cert file
3. Find the (soon-to-be) installed certificate
    1. Open BSTweaker File Manager and navigate to `/system/etc/security/cacerts`
    2. Note the 156 installed certificates in this directory, either by copying them into your Windows filesystem, or simply by highlighting all the files (hit Ctrl+A)
4. Install the root certificate
    1. Install Root Certificate Manager app and launch it
    2. Hit the folder icon on the top right to install from filesystem
    3. Under the ••• menu on the top right, select `Show internal filesystem`
    4. On the left side, find the cert file you added on step 2 and install it
5. Find the hashed certificate filename
    1. If you highlighted the files in BSTweaker earlier, scroll and look for a new, unhighlighted item in the list
    2. If you didn't, copy the 157 installed certificates to a separate directory, and find the new one, comparing it against the 156
    3. Note down this hashed certificate file name for the next section
6. Restore / Unroot BS5
    1. Hit `Unpatch` in BSTweaker
    2. Shut down the instance
    3. Hit `Lock` in BSTweaker
</details>

---

### 2. Installing the root certificate
1. Install virtualbox and ubuntu
2. Attach the `Root.vhd` file to the VM
    1. Navigate to `File > Virtual Media Manager` and hit `Add`
    2. Navigate to `C:\ProgramData\BlueStacks_nxt\Engine\Nougat32` and select `Root.vhd`
    3. Right-click your Ubuntu VM and hit `Settings`
    4. Navigate to `Storage`, right-click `Controller: Sata`, and select `Hard Disk`
    5. Select the `Root.vhd` file
3. Boot the VM and prepare your root ca cert file
    1. I don't know, I just upload the cert to catbox.moe and used `wget`
    2. You can probably do better
4. Mount the `Root.vhd` volume and copy the root ca cert file in
    1. `sudo su`
    2. Identify the device path, you can type `fdisk -l`, but it should be `/dev/sdb1`
    3. `mount -o rw /dev/sdb1 /mnt/sdb1`
    4. `cd /mnt/sdb1/android/system/etc/security/cacerts`
    5. Copy your root ca cert file here, and **make sure the filename matches the hashed filename obtained from the previous section**
5. Ensure the ownership and permissions are correct
    1. Check the ownership and permissions flag of the file you just added with `ls -lna`
    2. In my case, all the other files are owned by UID 1000, GID 1000, and permission flag 664 (`rw-rw-r--`), so
    3. `chown 1000:1000 a1b2c3d4.0`
    4. `chmod 644 a1b2c3d4.0`
6. Unmount the device and shut down the VM
    1. `cd /`
    2. `umount /dev/sdb1`

---

And that should be it!  
You can confirm if the cert has been added successfully by opening Root Certificate Manager app in Bluestacks 5.  
It should say that 157 certs are installed, not 156.

[1]: https://bstweaker.tk/
[2]: https://m.apkpure.com/root-certificate-manager-root/net.jolivier.cert.Importer
[3]: https://www.virtualbox.org/
[4]: http://archive.ubuntu.com/ubuntu/dists/focal/main/installer-amd64/current/legacy-images/netboot/mini.iso
[5]: https://www.cryptool.org/en/cto/openssl