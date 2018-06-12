Based on CORAL specific case https://github.ibm.com/vhu/c910env/issues/275

They have xCAT MN well configured database, admin also configured shared data directory. 

We can let xcatha.py "setup|activate|deactivate" become more flexible for all HA solution including CORAL case. 

All stages become customized.Use yaml file `HA.yaml` to contain all customized data.If user do not use `HA.yaml`, `xcatha.py` will use input parameters and default configuration as current usage. If user use `HA.yaml`, all customized data will overwrite the default configuration. 

Take the following HA.yaml as an example:
```
configure_share_data: no
configure_VIP: no
configure_hostname: no
switch_database: no
install_xcat:no
manage_service:yes

service_list:
   - mariadb
   - xcatd
   - named
   - dhcpd
   - ntpd
   - conserver
```

1. "dryrun" option can give a high level summary only based on HA.yaml, "dryrun" for "xcatha.py --activate -f /HA.yaml --dryrun" output is  as the similar with actually executation. The activate process is like this:
```
=====================================================================
Activate this NODE as xCAT primary MN:
=====================================================================
- Skip configure share data stage
=====================================================================
- Skip configure VIP stage
=====================================================================
- Skip configure hostname stage
=====================================================================
- Start following services:
2018-06-07 04:00:08,512 - DEBUG - systemctl start mariadb 
2018-06-07 04:00:08,512 - DEBUG - systemctl start xcatd 
2018-06-07 04:00:08,512 - DEBUG - systemctl start mariadb 
2018-06-07 04:00:08,512 - DEBUG - systemctl start xcatd 
2018-06-07 04:00:08,512 - DEBUG - lsdef -t site -i domain|grep domain 
2018-06-07 04:00:08,512 - WARNING - Long hostname is not in "/etc/hosts". "named" service will not be started
2018-06-07 04:00:08,512 - DEBUG - makedhcp -n 
2018-06-07 04:00:08,512 - DEBUG - makedhcp -a 
2018-06-07 04:00:08,512 - DEBUG - systemctl start ntpd 
2018-06-07 04:00:08,512 - DEBUG - makedhcp -n 
2018-06-07 04:00:08,512 - DEBUG - makedhcp -a 
```

2. The total HA.yaml content format is as following, "setup|activate|deactivate" process can depend on the following configuration to customize the specific stages. In `xcat_data_in_share_data` section, if user have configured some share data directory, the directory should be mark: ignore. If the directory need to be copied and configured by `xcatha.py`, it should be mark: configure

```
configure_share_data: no
configure_VIP: no
configure_hostname: no
switch_database: no
install_xcat:no
xCAT_version:2.14.1
manage_service:yes

DBtype: sqlite|mariadb|postgresql
VIP:10.5.106.5
VIP_NIC:eth0:0
hostname:bybc0605

share_data_directory: /HA
xcat_data_in_share_data:
   /install : ignore 
   /etc/xcat : configure
   /root/.xcat: ignore
   /var/lib/pgsql: ignore
   /tftpboot: configure

service_list:
   - postgresql
   - xcatd
   - named
   - dhcpd
   - ntpd
   - conserver
```
