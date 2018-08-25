# BuildEnvironment
You can find the code for the WebClient inside the <kbd>client</kbd> folder.
The initial project is based on [Create React App](https://github.com/facebook/create-react-app), please install all the needed requirements. 

# Run the Client
Use `npm start` inside the <kbd>client</kbd> folder and your browser will open the client for you.
To connect your development environment on your Computer with the running backend from the Sheasy App, you need to configure the backendHost variable inside `api-config` to your local ip and port of your app.


# Deploy the WebClient into the app
I configured the project be to hosted at <kbd>/web/</kbd>.
To build the production version of the client you have to `npm run build`. I configured the buildscript in **package.json** so that the builded files will be automatically copied to <kbd>../app/src/main/assets/web</kbd>.
