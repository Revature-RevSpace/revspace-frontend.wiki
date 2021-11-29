## Backend Server


## Frontend Server
The frontend app can be configured to be served or built in development mode or production mode. By default, serving the app runs in development mode, while building the app builds in production mode.

```sh
ng serve # serve the frontend test server in development mode
ng serve --configuration=production # serve the frontend test server in production mode
ng build --configuration=development # build the frontend's static files in development mode
ng build # build the frontend's static files in development mode
```

In development mode, the frontend web app looks for the backend API at `localhost:8080`. In production mode, the frontend web app uses the URL of the production server.

## Frontend Tester
