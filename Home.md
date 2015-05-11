## Connection & authentication
* session key: used for symmetric encryption (generic traffic)
* private/public keys: used for asymmetric encryption (session key transfer)

1. client -> server: connect
2. server: perform connection precheck, accept connection, create client and assign id
3. server -> client: precheck succeeded (`SvPublicKeyChallenge`)
4. client: generate private and public keys
5. client -> server: cl public key (`ClPublicKeyRespond`)
6. server: generate session key and encrypt it using cl public key
7. server -> client: encrypted session key, please login (`SvAuthChallenge`)
8. client: decrypt session key using cl private key
9. client: from now on encrypt traffic using session key
10. client -> server: login details (`ClAuthRespond`)
11. server: authenticate client (check login details, banlist, etc)
12. server -> client: connection result (`SvAuthResult`)

## File transfer
* XXX nitrocaster: todo