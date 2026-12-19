# Computer Networks Lab

Python socket programs covering DNS resolution, TCP file transfer, and UDP communication.

## Programs

| File | Description |
| --- | --- |
| `dns.server.py` | TCP DNS server that resolves domain names |
| `dns.client.py` | TCP client that sends a domain name to the DNS server |
| `first_program_server.py` | DNS server implementation for the first program |
| `first_program_client.py` | DNS client implementation for the first program |
| `tcpserver.py` | Receives a file and saves it in `received_files/` |
| `tcpclient.py` | Sends a file to the TCP server |
| `udp_server.py` | Receives UDP messages and sends a response |
| `udp_client.py` | Sends UDP messages to the server |

## Requirements

- Python 3
- Two terminals for each client-server exercise

## Run the Programs

Run each server before its client.

### DNS Resolution

```powershell
python dns.server.py
python dns.client.py
```

Enter a domain name such as `google.com` in the client.

### TCP File Transfer

```powershell
python tcpserver.py
python tcpclient.py
```

The client asks for the full path of the file to transfer. The server stores it in the `received_files` directory.

The TCP server listens on port `5001`, and the client uses `127.0.0.1` by default.

### UDP Communication

```powershell
python udp_server.py
python udp_client.py
```

Type `exit` in the UDP client to stop the conversation.

## Screenshots

### DNS Server

![DNS server terminal setup](assets/screenshots/dns-server.png)

![DNS server running](assets/screenshots/dns-server-running.png)

### DNS Client

![DNS client resolving google.com](assets/screenshots/dns-client.png)

### DNS Debugging

![DNS server and client in VS Code](assets/screenshots/dns-debug.png)

### TCP File Transfer

![TCP client file transfer](assets/screenshots/tcp-client.png)

![TCP server listening](assets/screenshots/tcp-server.png)

### UDP Communication

![UDP client message exchange](assets/screenshots/udp-client.png)
