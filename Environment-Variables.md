```sh
ng serve # serve the frontend test server in development mode
ng serve --configuration=production # serve the frontend test server in production mode
ng build --configuration=development # build the frontend's static files in development mode
ng build # build the frontend's static files in development mode
```

In development mode, the frontend web app looks for the backend API at `localhost:8080`. In production mode, the frontend web app uses the URL of the production server.
