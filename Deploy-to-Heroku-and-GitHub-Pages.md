Deploy `coin-hive-stratum` proxy **for free** to Heroku + `GitHub Pages` and avoid AdBlock.

## Server

Just deploy [this repo](https://heroku.com/deploy?template=https://github.com/cazala/coin-hive-stratum) to Heroku

[![Deploy to Heroku](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/cazala/coin-hive-stratum)

Just give a name to your Heroku app and hit `Deploy app`

<img width="710" alt="screen shot 2017-12-20 at 12 30 59 pm" src="https://user-images.githubusercontent.com/2781777/34215965-a9de249a-e585-11e7-8bb7-3ec247d1e40a.png">

This will deploy a proxy instance to your Heroku account, where you can manage it, scale it, see the logs, etc.

Now your proxy is accessible from `wss://my-awesome-proxy.herokuapp.com`.

This is **YOUR-SERVER-URL**.

## Assets

First, fork [this repo](https://github.com/cazala/coin-hive-stratum).

![fork](https://user-images.githubusercontent.com/2781777/33270099-a6af10da-d361-11e7-91ec-060d447fd1fb.gif)

Now, change its name to `my-proxy` (Settings > Rename).

<img width="359" alt="rename" src="https://user-images.githubusercontent.com/2781777/33243283-e1407e32-d2c1-11e7-8726-08b6728c0780.png">

This will create a github page under you github's account with all the required static assets.

After that you will be able to access the miner via `https://<YOUR-GITHUB-USERNAME>.github.io/my-proxy/m.js`

This is your **YOUR-CLIENT-URL**.

## Usage

Now instead of using CoinHive's miner:

```html
<script src="https://coinhive.com/lib/coinhive.min.js"></script>
```

You should use your miner like this:

```html
<script src="YOUR-CLIENT-URL?proxy=YOUR-SERVER-URL?pool=HOST:PORT"></script>
```

This is an example of how it should look like:

```html
<script src="https://cazala.github.io/my-proxy/m.js?proxy=wss://my-proxy.now.sh?pool=pool.supportxmr.com:3333"></script>
```

Also, instead of using the `CoinHive` global variable use `CH` (this is to avoid AdBlock), ie:

```html
<script src="https://cazala.github.io/my-proxy/m.js?proxy=wss://my-awesome-proxy.herokuapp.com?pool=pool.supportxmr.com:3333"></script>
<script>
  var miner = CH.Anonymous('MONERO_WALLET_ADDRESS');
  miner.start();
</script>
```
