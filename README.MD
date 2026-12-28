Nginx + Flask Docker Lab

A two-container application that serves a static page and a Flask API through Nginx. The browser connects to Nginx on port 8080. For API requests, Nginx forwards the original path to Flask at my-app:5000 on a shared Docker network.

Project layout

backend/
  Dockerfile
  app.py
  requirements.txt
html/
  index.html
nginx/
  Dockerfile
  default.conf

Run locally

Start Docker and run these commands from the project root. These steps assume the container names my-app and my-nginx and host port 8080 are available.

Build both images. The frontend uses the project root as its build context because its Dockerfile copies files from both nginx/ and html/.

docker build -t my-backend:latest ./backend
docker build -f nginx/Dockerfile -t my-frontend:latest .

Create the network once. If my-network already exists, reuse it.

docker network create my-network

Start Flask first so Docker can resolve my-app when Nginx starts. Only Nginx needs a port published to the host.

docker run -d --name my-app --network my-network my-backend:latest
docker run -d --name my-nginx --network my-network -p 127.0.0.1:8080:80 my-frontend:latest

Verify the application

Open the frontend and select Call /api/hello, or request the endpoint directly:

curl -i http://127.0.0.1:8080/api/hello

The verified response was HTTP 200 OK with content type application/json and this body:

{"message":"Hello from Flask!"}

Troubleshooting from this lab

Symptom

Cause and resolution

Nginx exited with host not found in upstream "backend".

The Flask container was named my-app and had no backend alias. Using proxy_pass http://my-app:5000; in the Nginx config aligned the upstream with the container name. After changing the config, rebuild the frontend image and recreate its container.

A request to /api returned HTTP 404.

Flask defines /api/hello. Requesting that exact path through Nginx returned the expected JSON. This is new line
