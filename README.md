# SC4MP Invites

An invite link server for the [SimCity 4](https://en.wikipedia.org/wiki/SimCity_4) Multiplayer Project (SC4MP) network. Uses [python 3.8.10](https://www.python.org/downloads/release/python-3810/) and [Flask](https://flask.palletsprojects.com/). Built to work with the [SC4MP API](https://github.com/sc4multiplayer/sc4mp-api).


## Running it locally

Install what it needs:

```
pip install -r requirements.txt
```

Then start it with the host and port to listen on:

```
python sc4mpinvite.py 127.0.0.1 5000
```

and open http://127.0.0.1:5000 in a browser.
