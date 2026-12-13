# Bitcoin Radio

**A 24/7 ambient stream you tune into, driven by what the Bitcoin network is doing right now.**

New transactions, fees and the general mood of the market become sound, and TouchDesigner turns the same signal into visuals. No charts, no numbers to watch: the network just hums in the background, louder when it is busy and calmer when it is quiet.

This is a fun side project, the first thing I started in 2026. It is a sketch, not a product.

## What is here

The core is a tiny Python listener. It asks [mempool.space](https://mempool.space/) for the most recent transactions and prints them as the first "signal" the sound and visuals will react to.

```sh
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python3 -m src.bitcoin_radio.main
```

You will see a few recent transactions with their size and fee. The audio engine and the TouchDesigner patch are not in this repository yet.

## Take the idea

Feel free to take the idea and build your own Bitcoin radio, with your own sounds, data and visuals. If you make one, I would love to hear it: [dodon.one](https://dodon.one/).

Made by [Kirill Dodon](https://github.com/kirilldodon2-ux).
