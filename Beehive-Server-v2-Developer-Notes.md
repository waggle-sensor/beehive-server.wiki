# Beehive Server v2 Developer Notes

## Registering Test Node

We'll just use the test node ID `0000000000000001`. You can use any 16 hex character string.

Create a test node with ID `0000000000000001`.

```sh
cd beehive-server/beehive-cert
./register-nodes 0000000000000001
```

Update rabbitmq users to include test node user.

```sh
cd beehive-server/beehive-rabbitmq
./update-node-users
```

Copy CA certificate located at `$BEEHIVE_ROOT/waggle/SSL/waggleca/cacert.pem`.

Copy node key and cert located at `$BEEHIVE_ROOT/waggle/SSL/nodes/node_0000000000000001`.
