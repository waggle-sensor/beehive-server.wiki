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

Copy CA certificate `cacert.pem` located at `$BEEHIVE_ROOT/waggle/SSL/waggleca/`.

Copy node credentials `cert.pem` and `key.pem` located at `$BEEHIVE_ROOT/waggle/SSL/nodes/node_0000000000000001/`.