API documentation can be found simply by opening /api.php in your browser

In order to enable api, you need to edit your config file and put `$g_api_enabled = true;`

Some API allow GET method, but most of them need be sent via POST, here are some examples using curl

Cookies must be operational for user sessions to work. --insecure option is useful in case you are using self-signed or untrusted certificate.
# Login
```
curl -X POST --insecure 'https://your-server/dns/api.php' -d 'action=login_token&token=test'  -c cookies -b cookies
{
    "result": "success"
}
```

# Check if you are logged in
```
curl -X POST --insecure 'https://your-server/dns/api.php' -d 'action=is_logged' -c cookies -b cookies
{
    "is_logged": true,
    "user": "test",
    "role": "root"
}
```
# List available zones
```
curl -X POST --insecure 'https://run-tools.homecredit.net/dns_dev/api.php' -d 'action=list_zones' -c cookies -b cookies
```