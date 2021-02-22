> please install TM-MISP first before add the add-on

## Download tm-to-misp.py from source

```bash
sudo curl https://raw.githubusercontent.com/chackco/tm-misp/master/tm-to-misp.py --output /var/www/MISP/PyMISP/examples/tm-to-misp.py
```

## Edit tmconfig.py to revise Deep Discovery Director URL

```bash
sudo vi /var/www/MISP/PyMISP/examples/tmconfig.py
```
- change ddd_url = 'https://10.0.0.100' to your Deep Discovery Director URL

```bash
	ddd_url = 'https://10.0.0.100'
```
- save tmconfig.py, press "ESC" and type :wq to save

## test run 

```bash
sudo python3 /var/www/MISP/PyMISP/examples/tm-to-misp.py
```

## install crontab to sync by interval

```bash
sudo crontab -e
```
- edit crontab to run every hour

```bash
0 * * * * python3 /var/www/MISP/PyMISP/examples/tm-to-misp.py
```

## Add Feed to MISP console
