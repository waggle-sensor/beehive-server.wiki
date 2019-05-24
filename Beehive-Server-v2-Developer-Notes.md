# Beehive Server v2 Developer Notes

## Registering Test Node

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