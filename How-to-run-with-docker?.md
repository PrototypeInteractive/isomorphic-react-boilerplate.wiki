How to run with docker? (WiP: probably it same can be done more elegant via Dockerfile)

* Download code (git clone <repo>)
* docker container run -it -d --name nodeDeb -p 80:8080 -v $(pwd)/isomorphic-react-boilerplate:/usr/src/ node:10-jessie
* docker exec nodeDeb npm --prefix /usr/src install /usr/src
* docker exec nodeDeb npm install -g nodemon
* docker exec nodeDeb npm --prefix /usr/src run dev /usr/src