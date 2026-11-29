
EX-1 Developing a Simple Webserver

Date:29/11/16

AIM:

To develop a simple webserver to serve html pages and display the Windows Specifications of your Laptop.

DESIGN STEPS:

Step 1:
HTML content creation.

Step 2:
Design of webserver workflow.

Step 3:
Implementation using Python code.

Step 4:
Import the necessary modules.

Step 5:
Define a custom request handler.

Step 6:
Start an HTTP server on a specific port.

Step 7:
Run the Python script to serve web pages.

Step 8:
Serve the HTML pages.

Step 9:
Start the server script and check for errors.

Step 10:
Open a browser and navigate to http://127.0.0.1:8000 (or the assigned port).

PROGRAM:
## PROGRAM

### 1. server.py

```python
from http.server import HTTPServer, SimpleHTTPRequestHandler

server = HTTPServer(("127.0.0.1", 8000),
                    SimpleHTTPRequestHandler)

print("Web Server Started!")
print("Open http://127.0.0.1:8000")

server.serve_forever()


<!DOCTYPE html>
<html>
<head>
    <title>TCP/IP Protocol Suite</title>
</head>
<body>
    <h1>TCP/IP Protocol Suite</h1>

    <h3>Name: A. Tribhuvan</h3>
    <h3>Register Number: 26012417</h3>

    <hr>

    <h2>Application Layer</h2>
    <p>HTTP, HTTPS, FTP, SMTP, DNS, DHCP</p>

    <h2>Transport Layer</h2>
    <p>TCP, UDP</p>

    <h2>Internet Layer</h2>
    <p>IP, ICMP, IGMP, ARP</p>

    <h2>Network Access Layer</h2>
    <p>Ethernet, Wi-Fi, PPP</p>

</body>
</html>


OUTPUT:
<img width="1665" height="970" alt="image" src="https://github.com/user-attachments/assets/91405401-1181-4848-8e6c-f9511ecfbf82" />


RESULT:

The program for implementing simple webserver is executed successfully.
