In epoch 7, the private message is not end to end encryption.
In epoch8, we plan to have end to end encryption

Since the RSA keypair needs to find a place to store. We cannot store in the browser. So the best place would be the state machine in A CML.

Every account can generate a RSA keypair. The key pair stored in the state machine as a paid key storage.

If a user can login to an inbox app. The inbox app B cml can verify this user via login, the B can ask state machine to get the RSA key. Then the B CML can decrypt message. 

Problem not solved yet: How could the A cml send private key to the browser? It might be HTTP no S between B CML and user browser. Sending plaint private key text is unsecure. 