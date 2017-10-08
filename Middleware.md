## Using Middleware

### Using `context` to store informations

### Sharing `context` across middlewares

#### Using Lambas
Many middlewares may depend on each other. For example just imagine an session mananger without cookies ... dont sounds right? Well. Then we need shared contexts in order to let the session middleware get access to the given cookies.

There always many streets to rome but always the same problem. Since crow makes heavy usage of templates its almost impossible to make each middleware know each other without eighter rewriting the current (oct 2017) middleware api or running into an chicken-egg issue.

Thats why using lambda is an easy solution. We just store some (one!) template related operation and use it later on.

```cpp
struct Sessions {
    /** our lambda function **/
    std::function<CookieParser::context& (crow::request& req)> lamGetCookieCtx;  

    /** stores an enviroment that allows us to access the cookies context **/
    template<typename ... Middlewares>   
    void init(crow::Crow<Middlewares...>& app) {
        lamGetCookieCtx = [&](crow::request& req) -> CookieParser::context& {
            CROW_LOG_INFO << "GET COOKIE CONTEXT";
            return app.template  get_context<CookieParser>(req);
        };
    }

    struct context
    {
        // whatever you need on your session
    };

    void before_handle(crow::request& req, crow::response& res, context& ctx)
    {
        auto& cookiectx = lamGetCookieCtx(req);
        // do stuff ...
    }
    
    void after_handle(crow::request&, crow::response& res, context& ctx)
    {
    }
};
```

The App setup might looks like this:
```cpp
    crow::App<CookieParser, Sessions> app;
    app.get_middleware<Sessions>().init(app);
```

This is it. With just 5 Lines of code you made an random Middleware available. The big pro on this solution is, that its just few lines of code. On the negative side you need to take, that you need to call init() once you got an main crow instance set. Also you need to repeat the same code again and again for each middleware you want to use.


## Writing Middleware