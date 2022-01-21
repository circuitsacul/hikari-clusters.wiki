hikari-clusters is a library that adds clustering functionality to hikari. Usage is as simple as:
```py
# brain.py
from hikari_clusters import Brain

Brain(
    host="localhost",
    port=8765,
    token="ipc token",
    total_servers=1,
    clusters_per_server=2,
    shards_per_cluster=3,
).run()
```
```py
# server.py
from hikari_clusters import Cluster, Server

class MyBot(Cluster):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)

        # load modules & events here

Server(
    host="localhost",
    port=8765,
    token="ipc token",
    cluster_launcher=ClusterLauncher(
        MyBot, bot_init_kwargs={"token": "discord token"}
    ),
).run()
```

Now you can run `python brain.py` and `python server.py` to launch your bot! The configuration will launch two clusters on a single server, but you can increase the number of servers (and just run `python server.py` on each VPS).