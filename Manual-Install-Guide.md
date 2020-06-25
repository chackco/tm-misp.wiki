## Start Installation Step
- Open browser to https://IP_of_MISP  i.e. https://192.168.0.100
- Login with **admin@admin.test/[ YOUR_PASSWORD ]**
- Click main menu [**Event Actions**]>[**Automation**]> save text after "Your current key is" i.e. **AAAAA**
- Login to MISP using SSH access with **misp/Password1234**
- Run command at shell >> 
```bash
sudo pip3 install pymisp
sudo pip3 install jwt
sudo pip3 install PyJWT
cd /var/www/MISP/PyMISP/examples
cp keys.py.sample keys.py
sudo chown www-data:www-data keys.py
curl https://raw.githubusercontent.com/chackco/tm-misp/master/tm-api.py --output /var/www/MISP/PyMISP/examples/tm-api.py
chown www-data:www-data tm-api.py
curl https://raw.githubusercontent.com/chackco/tm-misp/master/tmconfig.py --output /var/www/MISP/PyMISP/examples/tmconfig.py
chown www-data:www-data tmconfig.py
curl https://raw.githubusercontent.com/chackco/tm-misp/master/list_apex_so.py --output /var/www/MISP/PyMISP/examples/list_apex_so.py
chown www-data:www-data list_apex_so.py
curl https://raw.githubusercontent.com/chackco/tm-misp/master/list_ds_so.py --output /var/www/MISP/PyMISP/examples/list_ds_so.py
chown www-data:www-data list_ds_so.py
curl https://raw.githubusercontent.com/chackco/tm-misp/master/tm-misp.php --output /var/www/MISP/app/webroot/tm-misp.php
chown www-data:www-data /var/www/MISP/app/webroot/tm-misp.php
curl https://raw.githubusercontent.com/chackco/tm-misp/master/main.css --output /var/www/MISP/app/webroot/main.css
chown www-data:www-data /var/www/MISP/app/webroot/main.css
curl https://raw.githubusercontent.com/chackco/tm-misp/master/OpenSans-Regular.ttf --output /var/www/MISP/app/webroot/OpenSans-Regular.ttf
chown www-data:www-data /var/www/MISP/app/webroot/OpenSans-Regular.ttf
curl https://raw.githubusercontent.com/chackco/tm-misp/master/tmconfig.php --output /var/www/MISP/app/webroot/tmconfig.php
chown www-data:www-data /var/www/MISP/app/webroot/tmconfig.php
touch /var/www/MISP/PyMISP/examples/list_apex_so.txt
touch /var/www/MISP/PyMISP/examples/list_ds_so.txt
sudo vi keys.py
```

- press **[i]** in keyboard to start edit file

- change: misp_url to your url i.e. **'https://192.168.0.100'**
- change: misp_key to your key i.e. **'AAAAA'**
- change: misp_verifycert = **false**
- Sample >>
```bash
misp_url = 'https://192.168.0.100'
misp_key = 'AAAAA'
misp_verifycert = false
```
- press **[ESC]** in keyboard and type **:wq** to save file
- Test connected >>
```bash
python3 last.py -l 1h
```
- See if no error except unverified HTTPS request.... 
- Upload file **tm-api.py**,**list_apex_so.py**,**list_ds_so.py**,**tmconfig.py** to path **/var/www/MISP/PyMISP/examples**
- Upload file **main.css**,**OpenSans-Regular.tff**,**tm-misp.php** to path **/var/www/MISP/app/webroot**

## Create Apex Central API Key
> :warning: **NOTE**: 
>if you do not have Apex Central, please skip this

- Open Apex central console main menu > [**Administration**] > [**Settings**] > [**Automation API Access Settings**]
- Click "**+Add**"

<p align="center">
<img width="800" alt="Create new Apex Central API Key" src="https://github.com/chackco/tm-misp/raw/master/images/apex-central-new-api-key.png"><br>
Figure 3: Create new Apex Central API Key
</p>

- Type Application name i.e. **TM-MISP** and Click "**Save**"
- Copy (**Application ID**) and (**API key**) to notepad 

## Create Deep Security API Key
> :warning: **NOTE**: 
>if you do not have Deep Security, please skip this

- Open Deep Security Manager console main menu > [**Administration**] > [**User Management**] > [**API keys**] 
- Click "**New...**"

<p align="center">
<img width="800" alt="Create new Deep Security/Workload Security API Key" src="https://github.com/chackco/tm-misp/raw/master/images/deep-security-new-api-key.png"><br>
Figure 4: Create new Deep Security/Workload Security API Key
</p>

- Type Name: **TM-MISP**
- Select Role: **Full Access** (or role that have application control rulesets = Full)
- Click "**Next >**"
- Copy key in text box to notepad and click "**Close**"

## Edit tmconfig.php Config file
- Open browser to https://www.virustotal.com/gui/join-us
- Register account 
- Log in to account and click your profile in top right corner
- Click API key
- Copy your API key 

```bash
sudo vi tmconfig.php
```

- press **[i]** in keyboard to start edit file
- change vt_api_key to your virus total key
- Sample >>

```bash
$vt_api_key="00000";
```
 
- press **[ESC]** in keyboard and type **:wq** to save file


## Edit tmconfig.py config file

```bash
sudo vi tmconfig.py
```

- press **[i]** to start edit file

> :warning: **NOTE**: 
>if you do not have apex central please let use_url_base as ''
- change: use_url_base = **'https://Apex_central_ip'**
- change: use_application_id = **'Apex application id'**
- change: use_api_key = **'Apex api key'**

> :warning: **NOTE**: 
>if you do not have deep security please let ds_url_base as ''
- change: ds_url_base = **'https://dsm_ip:4119'**
- change: ds_api_key = **'Deep security api key'**
- Sample >>
```bash
use_url_base = 'https://192.168.0.101'
use_application_id = '7BB7B7E5-1111-0000-B9AE-7AA7E00041D6'
use_api_key = '6549019E-0000-1111-ABA6-3E423AD111C5'

ds_url_base = 'https://192.168.0.102:4119'
ds_api_key = '5A0EED36-1BC8-0000-1111-40999DC59F02:F2488EFD-2671-0CC7-90F6-500D2E074ABA:fLStNjL5y7roKHlLH7STKz8GFLCgKhAygLyZJ3UopKo='
```
- press **[ESC]** in keyboard and type **:wq** to save file
- Test Run command at shell >>
```bash
python3 tm-api.py
```

## Last Installation Step

- If no error, please create tm-api.sh and set crontab every 1 hour
```bash

echo '#!/bin/bash' > /home/misp/tm-api.sh
echo 'cd /var/www/MISP/PyMISP/examples' >> /home/misp/tm-api.sh
echo 'python3 tm-api.py' >> /home/misp/tm-api.sh
echo 'python3 list_apex_so.py > /var/www/MISP/PyMISP/examples/list_apex_so.txt'  >> /home/misp/tm-api.sh
echo 'python3 list_ds_so.py > /var/www/MISP/PyMISP/examples/list_ds_so.txt'  >> /home/misp/tm-api.sh
chmod +x /home/misp/tm-api.sh
sudo crontab -e
```
- press **[i]** in keyboard to start edit file
```bash
0 * * * * /home/misp/tm-api.sh
```
- press **[ESC]** in keyboard and type **:wq** to save file
- done!

## Test run

https://github.com/chackco/tm-misp/wiki/Post-Setup