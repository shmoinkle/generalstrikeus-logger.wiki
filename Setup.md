## Requirements

* Python 3, pip, and virtualenv already setup.

## General Steps

* Setup the virtulenv and install the dependencies 
```
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

* Export necessary environment variables
```
	SERVICE_ACCOUNT_FILE	- Path to service account JSON file OR:
	API_KEY					- Google API Key
	SHEET_ID				- Google Sheet ID

Optional environment variables:
	SHEET					- Worksheet index (default: 0)
	CELL					- Cell to read (default: "A2")
	REDIS_URL				- Redis connection URL (default: "redis://localhost:6379/0")
	REDIS_TS_KEY			- RedisTimeSeries key to store the va (default: "total")
```

## Install on TrueNAS 13.3 Core (what? why?)

* Create a new 13.5 jail, ensure it starts on boot
```
# Install packages (it's faster instead of pip installing them and building from source)
# You may not get the same versions outlined in the requirements.txt, but the script works fine
pkg update
pkg upgrade
pkg install redis80 gcc gmake py311-virtualenv py311-pip py311-pillow py311-cachetools py311-certifi py311-certifi py311-charset-normalizer py311-contourpy py311-cycler py311-fonttools py311-google-auth py311-google-auth-oauthlib py311-gspread py311-idna py311-kiwisolver py311-matplotlib py311-oauthlib py311-packaging py311-pyasn1-modules py311-pyasn1 py311-pyparsing py311-python-dateutil py311-redis py311-requests-oauthlib py311-requests py311-rsa py311-six py311-urllib3

# Pull down this repo and setup a venv with the system-site-packages flag
python3 -m venv --system-site-packages venv

# We have to build the RedisTimeSeries module from source
git clone --recurse-submodules https://github.com/RedisTimeSeries/RedisTimeSeries.git

# Build (lol, i'll add some stuff later)

# Install the module to /usr/local/lib/redis
# modify config to load it
vim /usr/local/etc/redis.conf
loadmodule /usr/local/lib/redis/redistimeseries.so

# Enable redis to start on boot
sysrc redis_enable
redis_enable: NO
sysrc redis_enable=YES
redis_enable: NO -> YES

# Start redis
service redis start
```


