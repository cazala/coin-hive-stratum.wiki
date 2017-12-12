<img width="1356" alt="pm2" src="https://user-images.githubusercontent.com/2781777/33243231-c162d55c-d2c0-11e7-9408-c3fb7fb699d0.png">

Run proxy with `pm2` and get load balancing, cluster mode, watch & reload, and live metrics.

First, install `pm2` and `coin-hive-stratum`:

```
npm i -g pm2 coin-hive-stratum
```

Then, create a `proxy.js` file:

```js
const Proxy = require("coin-hive-stratum");
const proxy = new Proxy({
  host: "pool.supportxmr.com",
  port: 3333
});
proxy.listen(8892);
```

If you want to access your proxy via `wss://` you will need to pass a private key and certificate files.

To generate your SSL certificates for your domain or subdomain follow this guide:

* [Use Certbot to retrieve Let's Encrypt SSL certificates](https://www.digitalocean.com/community/tutorials/how-to-use-certbot-standalone-mode-to-retrieve-let-s-encrypt-ssl-certificates)

Follow the steps and then just use those certificates in your proxy:

```js
const Proxy = require("coin-hive-stratum");
const proxy = new Proxy({
  host: "pool.supportxmr.com",
  port: 3333,
  key: require("fs").readFileSync("/etc/letsencrypt/live/yourdomain.com/privkey.pem"),
  cert: require("fs").readFileSync("/etc/letsencrypt/live/yourdomain.com/fullchain.pem")
});
proxy.listen(8892);
```

Finally, run the proxy using `pm2`:

```
pm2 start proxy.js --name=proxy --log-date-format="YYYY-MM-DD HH:mm"
```

Now you can monitor your proxy, see the logs and metrics like online miners, submitted shares, etc, using this command:

```
pm2 monit
```

To stop the proxy use this:

```
pm2 stop proxy
```
