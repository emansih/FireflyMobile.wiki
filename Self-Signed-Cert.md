Update: Starting from v2.0.2, `crt` format is now supported

There were many times where people had issues with regards to self signed cert. Starting from release v2.0.0, I have made it easier to use the my software together with self signed certs. No more importing via Android's cert store or hacking around with ADB! Of course this is all at your own risk. 

1. Locate your `SSLCertificateFile`(mine is located at `/etc/ssl/certs/selfsigned.crt`)

2. Convert your `crt` file to `pem` format

```
openssl x509 -in /etc/ssl/certs/selfsigned.crt -out $HOME/selfsigned.pem -outform PEM
```

3. Transfer cert to your mobile device. 
4. Pick the cert at PAT / OAuth screen 