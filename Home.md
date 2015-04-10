## Connection & authentication
* session key: used for symmetric encryption (generic traffic)
* private/public keys: used for asymmetric encryption (session key transfer)

1. client: generate private and public keys
2. client -> server: connection request + cl public key
3. server: perform connection precheck
4. server: generate session key
5. server: encrypt session key using cl public key
6. server -> client: encrypted session key
7. client: decrypt session key using cl private key
8. client: from now on encrypt traffic using session key
9. client -> server: login details
10. server: authenticate client (check login details, banlist, etc)
11. server -> client: connection result
