The following document uses Bluestacks 5.9 as example.  
With other emulators, you should be able to do the same as long as you can find the `Root.vdi` file.

## Pre-requisites
- A root CA certificate – use PCR Exporter to generate one
- [VirtualBox][3]
- [Ubuntu][4]

## Steps

### 1. Obtaining hashed certificate name
* Basically just the first line returned by the following command, and add `.0` as its file extension:  
  `openssl x509 -subject_hash_old -in mycert.pem`

* If you do not have `openssl` available, you can try to use a [Web OpenSSL][5].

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
    2. `umount /mnt/sdb1`

---

And that should be it!  
You can confirm if the cert has been added successfully by opening Root Certificate Manager app in Bluestacks 5.  
It should say that 157 certs are installed, not 156.

[1]: https://bstweaker.tk/
[2]: https://m.apkpure.com/root-certificate-manager-root/net.jolivier.cert.Importer
[3]: https://www.virtualbox.org/
[4]: http://archive.ubuntu.com/ubuntu/dists/focal/main/installer-amd64/current/legacy-images/netboot/mini.iso
[5]: https://www.cryptool.org/en/cto/openssl