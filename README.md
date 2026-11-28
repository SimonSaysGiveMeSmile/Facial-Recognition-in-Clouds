# Facial Recognition in Clouds (FRC)

Facial Recognition in Clouds is a Python face-authentication system (a university fourth-year project) that lets a user register and log in with their face, using a group of replicated recognition servers that elect a leader over UDP multicast.

![FRC Solutions sign-up page from the project's web interface: logo, a username field, and Sign up and Login buttons](docs/screenshot.jpg)

No live demo: the system runs as local Python processes on a LAN.

## Features

- **Face registration and login**: a user enters a username, the client captures a webcam photo, and the server stores a face encoding for registration or compares the new face against the stored one for login.
- **Confidence threshold**: login is granted only when the match confidence is 95% or higher; on success the stored encoding is refreshed with the newer face.
- **Replicated servers with leader election**: every server joins the multicast group `235.1.1.1:5000`. Servers run a bully-style election (highest process ID wins), the followers ping the leader every second, and a new election starts when the leader stops answering. Only the leader handles client requests.
- **Concurrent requests**: the leader handles each client request in its own thread.
- **Hashed usernames**: the client sends a SHA-256 hash of the lower-cased username, not the username itself.
- **Prototype front ends**: an HTML/JavaScript web interface (sign-up, camera and results pages) and an Android sign-up screen (Java).

## How it works

1. The client (`Client.py`) sends a `register` or `login` request with the hashed username to the multicast group over UDP.
2. The leader server (`Server.py`) checks whether the account exists and, if a photo is needed, opens a TCP socket on port 5001 and asks the client for a picture.
3. The client opens the webcam with OpenCV (press the space bar to capture), JPEG-encodes the frame and sends it base64-encoded over TCP.
4. The server detects the face and computes its encoding with `face_recognition` (dlib), then saves it as `<hash>.npy` in `images/` (register) or compares it with the saved encoding (login), and replies over UDP.

## Tech stack

- Python 3, `socket` (UDP multicast + TCP), `threading`, `pickle`
- [face_recognition](https://github.com/ageitgey/face_recognition) and dlib for face detection and encoding
- OpenCV (`cv2`) for webcam capture and image decoding, NumPy for storing encodings
- HTML, CSS and JavaScript web interface; Java (Android) sign-up activity

## Getting started

There is no requirements file; the dependencies below come from the imports in `Server.py` and `Client.py`. `face_recognition` needs dlib, which needs CMake and a C++ compiler (a dlib 19.24 source archive is included as `dlib-19.24.zip`).

```bash
pip install face_recognition opencv-python numpy

# The server loads and saves face encodings in an images/ folder next to Server.py
mkdir -p images

# Start one or more servers (each joins the multicast group and takes part in the election)
python Server.py

# In another terminal (needs a webcam)
python Client.py
```

At the client prompt type `register` or `login`, enter a username, then press the space bar in the camera window to take the picture. Type `help` for the list of commands and `quit` to exit.

Note: `Client.py` connects to the picture server at the hard-coded address `192.168.137.1`; change it to your server's IP. This is an academic prototype: messages are unauthenticated and serialized with `pickle`, so run it only on a trusted network.

## Project structure

```
Server.py                 leader-elected face-recognition server (current)
Server-UDP.py             variant of the server
Server-OG.py, Server.txt  earlier version of the server
Client.py                 command-line client with webcam capture (current)
Client-Backup.py, Client.txt, client code test 1.py   earlier client versions
Application.js            Android sign-up activity (Java source)
Example.py, Example2.py   minimal TCP socket server / client examples
Server-Client.zip         archive of the server and client scripts
4_Year_Project_Web_Interface_html_javascript-main (2).zip   web interface (sign-up, camera, results pages)
dlib-19.24.zip            dlib source archive
```

## License

No license file has been added to this repository yet.
