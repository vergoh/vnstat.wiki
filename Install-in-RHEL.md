## Disclaimer

These instructions assume

- the user wants to install using the source package instead of distribution provided packaging
- access to 'root' account or user with admin permissions
- use only distribution release specific instructions
- some basic Linux skills
- commands aren't copypasted blindly
- that the process is stopped in case of errors

## Red Hat Enterprise Linux 7 and later

Open a terminal and gain root permissions

```text
su -
```

Verify that root has been gained

```text
whoami
```

which should reply "root".

Install needed development packages

```text
yum install make gcc wget sqlite sqlite-devel
```

**optional** additional packages for image output support

```text
yum install make gd gd-devel
```

Get the latest release and extract it

```text
cd /usr/src
wget https://humdi.net/vnstat/vnstat-2.11.tar.gz
tar zxvf vnstat-2.11.tar.gz
```

Compile and install the binaries

```text
cd vnstat-2.11
./configure --prefix=/usr --sysconfdir=/etc && make all && make install
```

Install the service files and start the daemon

```text
cp -v examples/systemd/vnstat.service /etc/systemd/system/
systemctl enable vnstat
systemctl start vnstat
```

Verify that daemon process got started

```text
pgrep -c vnstatd
```

which should reply "1". A reply of "0" indicates that the process has failed to start.

## Red Hat Enterprise Linux 6

Open a terminal and gain root permissions

```text
su -
```

Verify that root has been gained

```text
whoami
```

which should reply "root".

Install needed development packages

```text
yum install make gcc wget sqlite sqlite-devel
```

**optional** additional packages for image output support

```text
yum install make gd gd-devel
```

Get the latest release and extract it

```text
cd /usr/src
wget https://humdi.net/vnstat/vnstat-2.11.tar.gz
tar zxvf vnstat-2.11.tar.gz
```

Compile and install the binaries

```text
cd vnstat-2.11
./configure --prefix=/usr --sysconfdir=/etc && make all && make install
```

Install the service files and start the daemon

```text
cp -v examples/init.d/centos/vnstat /etc/init.d/
chkconfig vnstat on
service vnstat start
```

Verify that daemon process got started

```text
pgrep -c vnstatd
```

which should reply "1". A reply of "0" indicates that the process has failed to start.
