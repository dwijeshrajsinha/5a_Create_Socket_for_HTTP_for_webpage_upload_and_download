# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download
## Algorithm

1.Start the program.
<BR>
2.Get the frame size from the user
<BR>
3.To create the frame based on the user request.
<BR>
4.To send frames to server from the client side.
<BR>
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
<BR>
6.Stop the program
<BR>
## Program
### CLIENT:
~~~
import socket
import webbrowser
from pathlib import Path

s = socket.socket()
s.connect(("localhost", 1236))

request = "GET / HTTP/1.1\r\nHost: localhost:1234\r\n\r\n"
s.sendall(request.encode())

data = b""
while True:
    part = s.recv(4096)
    if not part:
        break
    data += part

s.close()

# Separate the HTML content from the HTTP headers.
webpage = data.split(b"\r\n\r\n", 1)[1]

# Save the page and open it in the default browser.
filename = Path("download.html").resolve()
filename.write_bytes(webpage)
print("Webpage downloaded successfully!")
print("Saved as:", filename)

webbrowser.open(filename.as_uri())
~~~
### SERVER:
~~~
import socket

s = socket.socket()
s.bind(("localhost", 1236))
s.listen(1)

print("Server is waiting for client...")
conn, addr = s.accept()
print("Client connected:", addr)

request = conn.recv(1024).decode()
print("Request:", request)

with open("index.html", "rb") as f:
    webpage = f.read()

response = (
    b"HTTP/1.1 200 OK\r\n"
    b"Content-Type: text/html\r\n"
    b"Content-Length: " + str(len(webpage)).encode()
    + b"\r\nConnection: close\r\n\r\n"
    + webpage
)

conn.sendall(response)
print("Webpage sent successfully!")

conn.close()
s.close()
~~~
## OUTPUT

<img width="1917" height="1020" alt="image" src="https://github.com/user-attachments/assets/ccacf12f-6372-406d-8de7-1c30fc235a92" />

<img width="1917" height="1017" alt="image" src="https://github.com/user-attachments/assets/f7054588-a992-4620-a1fa-d65ca7fc3fd7" />

## Result
Thus the socket for HTTP for web page upload and download created and Executed
