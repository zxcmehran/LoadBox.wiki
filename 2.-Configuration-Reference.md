There are four configuration files:

* Shell scripts configuration: `configuration.sh`
* Aria2 configuration: `configuration.conf`
* Python scripts configuration: `scripts/configuration.py`
* Web UI configuration: `webui/configuration.js`

## Shell scripts: `configuration.sh`

### ARIA2C\_WORKING\_USER
The user used to run `aria2c` daemon. You *can* use `root` but it's NOT RECOMMENDED. 

You might need to use `root` if you are using `NETWORK_SYNC` and the network storages that used as the destination of moving downloaded files cannot be mounted by normal users. It's recommended to specify `user` option for your defined mount points in `/etc/fstab` to allow normal users to mount it.

### HTTP\_WORKING\_USER
The user used to run web server. You *can* use `root` but it's NOT RECOMMENDED. 

Using ports < 1024 requires root privileges. It's dangerous to run web servers as root. Use with caution.

### WEBPORT
Listening port for web interface. You can specify a `port` or a combination of `host:port` to limit listening to a specific network interface.

It's recommended to use ports > 1023. See `HTTP_WORKING_USER`.

### WEBUSER
The username used for web interface authentication. You can protect your web interface from unauthorized access this way.

It's required to define a `WEBPASS` if you wish to use authentication functionality.

Please note, It's not quite safe to only enable web authentication, because you will be still vulnerable to Man-in-the-middle attacks. Consider using HTTPS for maximum protection, unless you use it only on private networks without the risks of being compromised.

### WEBPASS
The password used in combination with `WEBUSER`. Check `WEBUSER` for more info.

### CERTFILE
You can protect entire `aria2c` RPC Interface and the web interface traffic from eavesdropping using HTTPS. It's recommended to use this option in combination with RPC Secret especially if you are using the system over the internet.

To enable HTTPS, you need a Certificate and Key file pair. You can use self-signed certificates but it's not quite secure.

Certificate file should be in `PEM` format and can optionally contain complete certificate chain as described in [Python Documentation](https://docs.python.org/2/library/ssl.html#certificate-chains).

Please note that certificate chain should not contain the private key. It should be defined separately in `KEYFILE` option.

Remember to set `conf_protocol()` flag in python scripts configuration file.

### KEYFILE
The private key file used for HTTPS wrapping. See `CERTFILE` option.

### DOWNLOAD\_DIR
Download target directory. It will be created automatically if not existing.

If you are using Flash Disk Hotplug functionality, you should select a directory in the Flash Disk.

If you want to download directly to a Network Storage, don't forget to define it's mount point in `DOWNLOAD_DIR_NFS` option to let the system to maintain the storage connection.

### DOWNLOAD\_DIR\_NFS
Set to NFS mount point if you are downloading DIRECTLY to a network storage. It will help to keep it mounted.

System will periodically check network storage availability and try to remount it if the connection is lost. It will automatically pause downloads till the storage gets back online.

Note that the network storage should be defined in `/etc/fstab` to use this functionality. See `ARIA2C_WORKING_USER` for a note.

### DOWNLOAD\_HOTPLUG
If you want to use flash hotplug, specify a directory to mount plugged devices on. Please make sure that it's a existing directory.

There is no need to define anything in `/etc/fstab`. The script will automatically mount any device that gets plugged in.

**Note:** Pay attention not to plug more than one device at a time. You may experience unexpected behaviors. It's a work in progress.

### NETWORK\_SYNC
Network sync allows you to move completely downloaded files from the disk to a network storage just right after finishing the download.

Note that this is not relevant to`DOWNLOAD_DIR_NFS` option at all.

You can define two destinations for this purpose. If the first one is connected, the file will be transferred there. If not, it will try the second one. If none of these two were available, it will wait till one of them gets available.

You need to define the network path(s) in your `/etc/fstab` file.

### NETWORK_DIR1
The mount point of first Network Storage used for Network Sync.

### NETWORK_SUBDIR1
The directory on the first Network Storage to place downloaded files into. It should be defined relative to `NETWORK_DIR1` path

**Note:** `NETWORK_DIR2` and `NETWORK_SUBDIR2` are used as fallback if the first location gets unavailable.

### SYNCNFS\_RETRY\_TIMEOUT
Timeout to retry Network Sync task if it failed.

### DIRECTNFS\_RETRY\_TIMEOUT
Timeout to retry connecting NFS storage that is used as direct downloading location.

### DIRECTNFS\_CHECK\_INTERVAL
Time interval to check if NFS connection used as direct downloading location is still alive.

### HOTPLUG\_CHECK\_INTERVAL
Time interval to check if Hotplug Flash storage location is still mounted and accessible.


## Aria2: `configuration.conf`
Aria2 originally has [a long list of configuration options](http://aria2.sourceforge.net/manual/en/html/aria2c.html), but we just discuss the relevant ones.

### rpc-listen-port
The port to listen for aria2 RPC endpoint. Possible values are 1024 - 65535. Defaults 6800. It's better to use another port for security reasons.

Remember to set `conf_port()` option in python scripts configuration file.

### rpc-secret
A secret key used for authorization between Web Interface and aria2 RPC endpoint. Use a long random value. It's recommended to use this option in combination with HTTPS especially if you are using the system over the internet. 

You can use `rpc-user` and `rpc-passwd` instead. Although, these two are deprecated.

Remember to set `conf_auth_token()` or `conf_auth_userpass()` option in python scripts configuration file.

### input-file
This file is used to store download file list for later usages.
If you consider change filename, remember to change `save-session` option and `SAVEFILE` variable in `startup.sh` file.

### disk-cache
As [described](http://aria2.sourceforge.net/manual/en/html/aria2c.html#cmdoption--disk-cache):

>Enable disk cache. If SIZE is 0, the disk cache is disabled. This feature caches the downloaded data in memory, which grows to at most SIZE bytes. ... The one advantage of the disk cache is reduce the disk I/O because the data are written in larger unit and it is reordered by the offset of the file.

It's recommended to use disk cache to extend storage lifetime. Using a small cache or disabling this feature can kill the flash memory pretty fast.

### file-allocation
File allocation Method. It can be a pain if it takes so much time. Read about it [here](http://aria2.sourceforge.net/manual/en/html/aria2c.html#cmdoption--file-allocation).

### Other Options
Error Logging is limited to `error` level. Console logging is also limited to `warn` level. Console logging can be useful for debugging system if you boot into CLI mode.

Other options are straightforward. You can read the full documentation [here](http://aria2.sourceforge.net/manual/en/html/aria2c.html#cmdoption--file-allocation).

## Python scripts: `scripts/configuration.py`

### conf_address()
RPC Endpoint address, relative to system itself. Usually `127.0.0.1` or `0.0.0.0` would do the trick. You might need to specify Fully Qualified Domain Name if you are using HTTPS Certificates. This is because of HTTPS protocol requirements.

### conf_port()
The port that aria2 RPC endpoint is listening on. It should be identical to `rpc-listen-port` option in aria2 configuration.

### conf_auth\_token()
A secret key used for authorization on RPC endpoint.  It should be identical to `rpc-secret` option in aria2 configuration.

you can use `conf_auth_userpass()` if you decided to use `rpc-user` and `rpc-passwd` combination.

### conf_protocol()
If you are using HTTPS by defining `CERTFILE` and `KEYFILE` options, set this option to `1`.

### conf_cron\_maxspeed()
Used by speed limiter script to set maximum overall download speed. You can append `K` or `M` (`1K` = `1024`, `1M` = `1024K`)

## Web UI: `webui/configuration.js`
Every configuration you make on Web interface will be available to everybody who has access to Web interface. You have two choices. One is to leave the default configurations and manually set the connection details like IP, Port and Secret Token on every browser to let Web UI store it as a cookie in your local system. The second one is to configure this file and put authentication on Web interface to protect it from unauthorized access using `WEBUSER` and `WEBPASS` options and even better, HTTPS Protection.

The only important portion of this file is `$authconf`constant.

### host
The RPC Interface publicly accessible host address (in your desired scope, Internet or Local Network). You might need to specify Fully Qualified Domain Name if you are using HTTPS Certificates. This is because of HTTPS protocol requirements.

### port
The port that aria2 RPC endpoint is listening on. It should be identical to rpc-listen-port option in aria2 configuration.

### encrypt
If you are using HTTPS by defining `CERTFILE` and `KEYFILE` options, set this option to `true`.

### auth.token
Uncomment and set your secret key used for authorization on RPC endpoint. It should be identical to `rpc-secret` option in aria2 configuration.

You might use `user` and `pass` if you used  `rpc-user` and `rpc-passwd` combination. 
