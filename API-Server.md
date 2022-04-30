# API Server

## Endpoints

### /v1/ip/last
You can get the last data from the main.py script. 

### /v1/ip/check
Check the IP Adress Range. You can Post a JSON:

Example:
> {"first_ip":123, "last_ip":200 }

If no JSON send it will use the default from 0 to 255 IP adress

### /v1/system/check

Check the System Status