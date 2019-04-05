If you're behind a proxy and you want to check for new updates in Archi, then you may add the following lines to the archi.ini file

```
-Dhttp.proxyHost=<proxy name or IP address>
-Dhttp.proxyPort=<proxy port>
-Dhttp.proxyUser=<username if credentials are required>
-Dhttp.proxyPassword=<password if credentials are required>
-Dhttps.proxyHost=<proxy name or IP address>
-Dhttps.proxyPort=<proxy port>
-Dhttps.proxyUser=<username if credentials are required>
-Dhttps.proxyPassword=<password if credentials are required>
-Djdk.http.auth.tunneling.disabledSchemes=
-Djdk.http.auth.proxying.disabledSchemes=
```

(Thanks to Hervé Jouin - https://github.com/archimatetool/archi/issues/463)