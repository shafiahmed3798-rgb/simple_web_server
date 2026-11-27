# EX01 Developing a Simple Webserver

# Date:11/4/2026
# AIM:
To develop a simple webserver to serve html pages and display the configuration details of laptop.

# DESIGN STEPS:
## Step 1:
HTML content creation.

## Step 2:
Design of webserver workflow.

## Step 3:
Implementation using Python code.

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver.

# PROGRAM:
```
from http.server import HTTPServer, BaseHTTPRequestHandler

content = '''<html>
<h1>Hello Everyone!!!</h1>
</html>'''

class Myserver(BaseHTTPRequestHandler): 
        def do_GET(self):
                print ("Get request received...")
                self.send_response(200)
                self.send_header("Content-Type", "text/html")
                self.end_headers()
                self.wfile.write(content.encode())

print("This is my server")
server_address = ('',8000)
httpd = HTTPServer(server_address,Myserver)
httpd.serve_forever()
```
# OUTPUT:

<img width="1920" height="1079" alt="image" src="https://github.com/user-attachments/assets/11ddf06f-438c-461c-9cf3-71516c09f9e7" />


# RESULT:
The program for implementing simple webserver is executed successfully.
