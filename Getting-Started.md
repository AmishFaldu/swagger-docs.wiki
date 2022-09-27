## Contents
1. [Installing](#install)
2. [Typescript compiler configuration](#typescript-config)
3. ["Hello World!"](#hello-world)
4. [What's Next?](#whats-next)

## <a name="install"></a> Installing
To install this package in your project use below command
```
npm i swagger-docs --save-exact
```
The optional `--save-exact` will pin this dependency to a specific latest version.

## <a name="typescript-config"></a> Typescript compiler configuration
This library uses typescript decorator and reflect metadata feature. This is not enabled by default, to enable it add the following 2 lines to your `tsconfig.json` file
```
{
  ...,
  "compilerOptions": {
    ...
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    ...
  },
  ...
}
```
That's it! Your typescript configuration is completed

## <a name="hello-world"></a> Hello World!
This will show simplest use of swagger-docs, for more complex examples go [here](https://github.com/AmishFaldu/swagger-docs/wiki/Examples)

Follow the steps to write your first hello world in swagger-docs
1. Define route that your app will be serving. To do that we will define a `controller` class, which basically functions as router to store all your related routes.
    ```
    @Controller({ route: "" })
    class HelloWorld {
      @Get()
      hello(): string {
        return "Hello World!"
      }
    }
    ```
2. Create web app using express
    ```
    const app = express();
    ```
3. Create swagger configuration
    ```
    const swaggerConfig = new SwaggerConfig()
    .setTitle("Hello world swagger")
    .setVersion("1.0.0")
    .setDescription("Hello world swagger description")
    .finalizeConfig();
    ```
4. Bootstrap your controllers to express app
    ```
    const appConfig = new AppConfig(swaggerConfig);
    appConfig.bootstrapControllersToApp(app, [HelloWorld]);
    ```
5. Prepare your app to serve swagger UI
    ```
    const swaggerDocs = new SwaggerDocs(appConfig.getSwaggerDocument());
    swaggerDocs.setup(app, "api-explorer");
    ```
6. Start express server
   ```
   app.listen(3000, () => {
     console.log("Listening");
   });
   ```

Now go to `http://localhost:3000/api-explorer`. You can see beautiful swagger API docs for your hello world API.

![Screenshot 2022-09-27 at 12 44 35 PM](https://user-images.githubusercontent.com/46478801/192458923-d239ad6c-489a-4218-a1b1-93b45bbe713c.png)

### <a name="whats-next"></a> What's Next?
Next you can start looking for more [complex examples](https://github.com/AmishFaldu/swagger-docs/wiki/Examples) and start integrating library with your project.
