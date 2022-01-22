hikari-clusters comes with a builtin IPC system using websockets. The IPC has some builtin commands and events, but you should really write your own commands and events (to avoid confusing behaviour). Built-in commands are non-public and may change at any time.

## Creating commands
For the most part, you will only be writing and using commands from the `Cluster`, but you can also do it from `Brain` and `Server`.

```py
class MyBot(hikari.GatewayBot):
    cluster: hikari_clusters.Cluster

    def __init__(*args, **kwargs):
        super().__init__(*args, **kwargs)

        self.cluster.ipc.commands.include(COMMANDS)

    async def get_all_stats(self):
        # send the command to all clusters
        responses = await self.ipc.send_command(self.ipc.cluster_uids, "get_cluster_stats")

        guilds = 0
        users = 0

        # iterate over the response values and add the stats
        for r in respones.values():
            if not isinstance(r, hikari_clusters.payload.OkResponse):
                # sometimes this won't be OkResponse; Some alternatives are:
                # - NoResponse: The cluster didn't respond. It probably disconnected.
                # - ResponseNotFound: The command wasn't found
                # - ResponseTraceback: The command raise an exception
                continue
            # r.data is the dictionary returned by the command
            guilds += r.data["guilds"]
            users += r.data["users"]
        return guilds, users# 


COMMANDS = hikari_clusters.commands.CommandGroup()


@COMMANDS.add("get_cluster_stats")
async def get_cluster_stats(pl: hikari_clusters.payload.PAYLOAD):
    return {"guilds": 50, "users": 500}  # some fake stats