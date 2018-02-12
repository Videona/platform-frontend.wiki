Yap, this is now using Docker. And you will need some environment variables to make it run. Until we document the full proccess, I'm letting here the main variabes:

 - `NODE_ENV`: The running environment (production, development...)
 - `FRONTEND_PORT`: The port you use to execute the development server
 - `FRONTEND_HOST`: The host you use to execute the development server
 - `BACKEND_API_URL`: The backend API URL you want your frontend to call

An example of how this vars might look like would be:

```
NODE_ENV=development
FRONTEND_PORT=8080
FRONTEND_HOST=127.0.0.1
BACKEND_API_URL=http://localhost:3000
```

Soon we'll add more info about how to deploy it. For now, this is the basic data you need in combination with some google searches.

```
docker build . -t frontend
docker run -d -t -e NODE_ENV='development' -e FRONTEND_PORT='8080' -e FRONTEND_HOST='127.0.0.1' -e BACKEND_API_URL='http://localhost:3000' frontend
```