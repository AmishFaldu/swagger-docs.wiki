## Content
1. [More examples](#more-examples)
2. [What's Next?](#whats-next)

## <a name="more-examples"></a> More examples
This is where we explore a great variety of complex examples, which can be used to power your swagger UI
1. Add Path and Query parameters to your API
    ```
    @Controller({ route: "" })
    class HelloWorld {
      @Get(":path")
      hello(
        @PathParam("path") path: string,
        @QueryParam("query") query: string
      ): string {
        return "Hello World!";
      }
    }
    ```
    ![Screenshot 2022-09-29 at 12 47 13 PM](https://user-images.githubusercontent.com/46478801/192965366-08ffba7e-409b-4a51-a04b-33ea97a8a946.png)

2. Add request body
    ```
    enum TestEnum {
      ONE = "One",
      TWO = "Two",
    }

    class ExampleDTO {
      @IsString()
      example: string;

      @IsEnum(TestEnum)
      exampleEnum: TestEnum

      @IsArray("Boolean")
      exampleBoolean: boolean[]
    }

    class RequestBodyDTO {
      @IsString()
      string: string;

      @IsBoolean()
      boolean: boolean;

      @IsNumber()
      number: number;

      @IsEnum(TestEnum)
      enum: TestEnum;

      @IsObject()
      object: ExampleDTO;

      @IsArray("String")
      array: string[]
    }

    @Controller({ route: "" })
    class HelloWorld {
      @Post(":path")
      hello(
        @PathParam("path") path: string,
        @QueryParam("query") query: string,
        @Body() body: RequestBodyDTO,
      ): string {
        return "Hello World!";
      }
    }
    ```
    ![Screenshot 2022-09-29 at 1 08 19 PM](https://user-images.githubusercontent.com/46478801/192969820-433fa8c9-15b5-425c-bc14-82b87ef9e307.png)

3. Use middleware for api route
    ```
    const middleware = (
      req: express.Request,
      res: express.Response,
      next: express.NextFunction,
    ) => {
      res.sendStatus(200);
      next();
    };

    @Controller({ route: "" })
    class HelloWorld {
      @RouteMiddleware([middleware])
      @Get(":path")
      hello(
        @PathParam("path") path: string,
        @QueryParam("query") query: string
      ): string {
        return "Hello World!";
      }
    }
    ```
    This will execute middleware and send 200 status code with no data

4. File upload
    ```
    const upload = multer();

    @Controller({ route: "" })
    class HelloWorld {
      @RouteMiddleware([
        upload.fields([
          { name: "file", maxCount: 2 },
        ])
      ])
      @Post()
      hello(
        @File("file", { maxFiles: 2 }) file: any[]
      ): string {
        return "Hello World!";
      }
    }
    ```

    ![Screenshot 2022-09-29 at 1 15 58 PM](https://user-images.githubusercontent.com/46478801/192971482-36062d88-8107-49c4-8acb-b22bc9ee3d04.png)

5. Add metadata to route handlers
    ```
    const upload = multer();

    @RouteTag("Hello world!")
    @Controller({ route: "" })
    class HelloWorld {
      @RouteSummary("This is hello world route")
      @RouteDescription("This is hello world route")
      @RouteDeprecated()
      @RouteMiddleware([
        upload.fields([
          { name: "file", maxCount: 2 },
        ])
      ])
      @Post()
      hello(
        @File("file", { maxFiles: 2 }) file: any[]
      ): string {
        return "Hello World!";
      }
    }
    ```
    ![Screenshot 2022-09-29 at 1 23 37 PM](https://user-images.githubusercontent.com/46478801/192973313-db9581fe-1c4c-4f32-8a6e-c601dfebfd52.png)


## <a name="whats-next"></a> What's Next?
These complex examples are just to show off how to create great API docs, but as with everything sky is the limit. You can now start with [API Reference](https://github.com/AmishFaldu/swagger-docs/wiki/API-Reference) and build powerful swagger UI.

