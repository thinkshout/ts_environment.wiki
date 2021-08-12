### No more "Your connection is not private" warnings!

Get on the latest version of ts_environment (this repo):

```
cd ~/ts_environment
git checkout master
git pull
```

Run the SSL script, which will generate a new SSL cert for nginx/localhost:

```
./scripts/ssl.sh
```

Now you can manually trust the cert in OSX with instructions from the internet e.g. [Adding the Certificate to macOS Keychain](https://deliciousbrains.com/https-locally-without-browser-privacy-errors/#macos-keychain)

The new cert will be valid for every site folder in your `~/Sites` directory. The next time you add a site, you'll need to repeat this process in order for the SSL certificate to be trusted for the new site.

(The cert you created with the script above now lives at `$(brew --prefix)/etc/nginx/ssl/dev.crt`.)