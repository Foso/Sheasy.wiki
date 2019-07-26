# Run the client
Use `./gradlew -t web:webpack-run` inside the <kbd>Sheasy</kbd> folder. The Client will be hosted at http://localhost:8080/#/

When the client is hosted at "localhost" all network calls will be redirected to the **testingAddress**, which is configured in **ApiConfig.kt**. Otherwise all calls will be send to the ip address where your server is running.

# Deploy the WebClient into the app
Use the `deployToAppAssets` gradle task to build  the client project and copy files directly into the assets folder of the app project

Use the `serverPrepare` task inside the <kbd>web</kbd> folder. This task will build the project and copy the files inside the <kbd>deploy</kbd> folder. Replace the files inside <kbd>app/src/main/assets/web</kbd> with the files of the deploy folder
