# Printing pubkey for zmq
Last 32-bytes are the pubkey, zmq wants it in z85-encoding:
`sudo tail -c32 zmq_privkey | basenc --z85`

