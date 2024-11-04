These are the internal workings of the fresh-bun project. An application developer probably don't need to know all the details to use this project.

# AppServer
The app server is a thin layer on top of Bun.Serve. It mainly wraps the Bun.serve and provides a middleware runner, along with building contexts (middleware context, app context and request context) for the incoming requests.

## The contexts
In fresh-bun there are three distinct types of context, which are somewhat interlinked but not the same.

### App context
The app context gets created one time for the whole application. Holds information that is application wide, for example the root directory from where the application got started, the server's port number, middlewares registered etc.

### Request context
The request context gets created on per request basis. It holds the incoming request object in Bun.serves' fetch function. The "server" object which is also another argument of the fetch function. On top of the request it provides facility to add arbitrary property, a infrastructure for authentication mechanism, and also the app context.

Note that authentication is not built in, it is job of middlewares. Request context just provides a way to hold the authentication information.

### Middleware context
The middleware context holds the request context. On top of request context it provides mechanism to move forward to the next middleware in the pipeline. For that purpose it provides two methods:

#### moveForward()
This method allows moving through middleware pipeline without waiting for the response from next middleware in the line. Basically it provides an iterative approach where one middleware finishes it's job and passes the control on to the next one in the line.

#### consumeNext()
This method allows moving through the middleware pipeline waiting for the response from the next middleware in the line. If current middleware requires the response given by next middleware in the line, this function is to be used. It provides a recursive approach to move forward in the pipeline which works like a Russian doll model.


#### Which function to use?
We can mix and match these functions depending the need of middleware we are writing. If our middleware needs to deal with the response (read it, modify it) then use consumeNext. If we need to ensure that the next in line middleware has completed by the time we exit the middleware then use consumeNext. 

If we just want to move to next middleware and the work of current middleware is already done then use moveForward.

## Why 3 different contexts?
I did not want to pollute the prototype of the request object, so I came up with the concept of request context. However during the course of implementation I came to realization that the request context behaves slightly differently based on where it is being used. So, I further divided it into middleware context. Then I noticed that I was initializing some property of these objects on every request, which I moved to app context and passed app context as a whole instead of populating properties.

# Creating app server:
```ts
import { AppServer } from "@fresh-bun/lib/app-server";

const appServer = new AppServer(import.meta.dir);
appserver.listen();
```

This starts an app server running on port 3000. To start server on a different port you can provide port number to the listen method, e.g.
```ts
import { AppServer } from "@fresh-bun/lib/app-server";

const appServer = new AppServer(import.meta.dir);
appserver.listen(5000);
```

However, it is important to notice that server itself does nothing. Which is a great segway to our next topic.

# The middleware
Going through the list of contexts you are already introduced to the word middleware. The concept of middleware is pretty similar to one found in other libraries like expressjs. It is a piece of function that can handle the incoming request and provide a response back. Additionally it can also call next middleware in the pipeline.

## The pipeline
We have used the word pipeline quite a bit in this article. What is the pipeline? It is a sequence of middlewares. The middleware are registered in a sequence, and the pipeline runs one middleware at a time in the same order in which the middleware was registered.

## Creating middleware
A middleware can be written as a function or using defineMiddleware helper function. That needs to be registered to app server using the "use" method.

```ts
import { AppServer } from "@fresh-bun/lib/app-server";

const appServer = new AppServer(import.meta.dir);
appServer.use(async (ctx) => {
  expect(ctx.appContext.port).toBe(server.port);
  return new Response("Hello world");
});
appserver.listen();
```
Now this creates a server that responds with "Hello world" for every request.

This gives the general idea about how fresh-bun's core is built. The cores itself does provide an infrastructure to built upon, but as already mentioned application developers may not need to deals with AppServer directly. Only part they may have to deal with is the middleware, since they might need to build a custom middleware for their specific project requirement.

As you might have noticed there is nothing related to routing or jsx in the core. These are provided by the runtime middlewares.