- **If you not use proxy** , Run command to update TM-MISP to latest version

```bash
curl -L https://raw.githubusercontent.com/chackco/tm-misp/master/update.sh | sudo bash -s
```

- **If you use proxy** , change to your proxy ip and port and Run this command to update TM-MISP to latest version, in example we use 10.1.1.1:8080 as sample proxy

```bash
curl -k -x 10.1.1.1:8080 -L https://raw.githubusercontent.com/chackco/tm-misp/master/update.sh | sudo bash -s 10.1.1.1:8080
```


- Make sure you add new option in /var/www/MISP/PyMISP/examples/tmconfig.py
```bash
insert_mode = 'manual'
use_url_base = 'https://192.168.0.101'
use_application_id = '7BB7B7E5-47BA-4073-B9AE-7AA7E00041D6'
use_api_key = '6549019E-FBF2-428B-ABA6-3E423AD111C5'

ds_url_base = 'https://192.168.0.102:4119'
ds_api_key = '5A0EED36-1BC8-2FA1-2D36-40999DC59F02:F2488EFD-2671-0CC7-90F6-500D2E074ABA:fLStNjL5y7roKHlLH7STKz8GFLCgKhAygLyZJ3UopKo='
```


- Make sure you add new option in /var/www/MISP/app/webroot/tmconfig.php
```bash
$vt_api_key="00000";
$ddd_url = "https://8.8.8.8/blu/urlshare.txt";
```