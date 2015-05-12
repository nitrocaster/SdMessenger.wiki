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
1. cl1 -> sv: file transfer request \[receiver + file name + file size + blocksize + checksum\] (`ClFileTransferRequest`)
2. sv -> cl2: routed request (`SvFileTransferRequest`)
3. cl2 -> sv: accept \[blocksize\] / reject transfer (`ClFileTransferRespond`)
4. sv: select block size, initialize file transfer session
5. sv -> cl1: \[session info\] (`SvFileTransferResult`)
6. cl1 -> sv: \[sid + data\] (`CsFileTransferData`)
7. sv: update session info
8. sv -> cl2: routed message (`CsFileTransferData`)
9. cl2: verify checksum of received file
10. cl2 -> sv: verification succeeded/failed (`ClFileTransferVerificationResult`)
11. sv: delete file transfer session
12. sv -> cl1: routed message (`ClFileTransferVerificationResult`)

Any side (cl1/cl2) can abort file transfer using `CsFileTransferInterruption` message.
