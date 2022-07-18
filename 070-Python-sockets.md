Create two files, `send_client.py` and `recv_server.py`. Copy the following into the respective files:


```python
## send_client.py

import socket

HOST = 'localhost'    # The remote host
PORT = 50008          # The same port as used by the server
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect((HOST, PORT))
s.sendall('Hello, world'.encode("UTF"))
s.close()
```

```python
## recv_server.py

import socket
import time

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
HOST = ''                 # Symbolic name meaning all available interfaces
PORT = 50008              # Arbitrary non-privileged port

s.bind((HOST, PORT))
s.listen(1)

conn, addr = s.accept()
with conn:
    print('Connected by', addr)
    data = conn.recv(1024).decode("UTF")
    print(data)
    
time.sleep(1)
s.close()
```

We're going to use these to simulate aspects of how SDRs handle data.

The plan:

- Discuss sending "on" and "off". Discuss limitations.
- Simulate sending 3 Hz wave and "off". Verify visually.
- 
