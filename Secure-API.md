## Secure API
Some critical application needs more protection than the normal tls/ssl. This option will facilate Client & Server to have addtional security by wrapping orginal json object using the shared secret. 

### How to enable
This option is easy to enable by passing the server options during the initialization.
```
// pk -> ecdh private key, to pass nil to generate automatically
// licenseKey -> License key will checked by server, client has to send the license key in the 'licensekey' header in every request
s, err := ensweb.NewServer(cfg, nil, log, ensweb.EnableSecureAPI(pk, licenseKey))
```


