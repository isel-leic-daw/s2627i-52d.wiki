**Lessons:**
* _08-09-2026_ - [Lesson 01 - DAW intro and distinguish from IPW and LS](#lesson-01)
* _09-09-2026_ - [Lesson 02 - Browser as JS host; Vite; TypeScript](#lesson-02)
* _15-09-2026_ - [Lesson 03 - React Intro; React and ReactDom API; JSX;](#lesson-03)
* _16-09-2026_ - [Lesson 04 - Reconciliation; React Components;](#lesson-04)
* _22-09-2026_ - [Lesson 05 - State and React Hooks](#lesson-05)
* _23-09-2026_ - [Lesson 06 - Effects;](#lesson-06)
* _29-09-2026_ - [Lesson 07 - useRef; Modelling Typed State; Reducer;](#lesson-07)
* _30-09-2026_ - [Lesson 08 - useContext](#lesson-08)
* _06-10-2026_ - Lesson 09 - Assignment 01 - Q&A and progress review
* _07-10-2026_ - Lesson 10 - Assignment 01 - Q&A and progress review
* _13-10-2026_ - Lesson 11 - Assignment 01 - Discussions
* _14-10-2026_ - [Lesson 12 - Client-Side Routing; History API; React Router;](#lesson-12)
* _20-10-2026_ - [Lesson 13 - Spring MVC;](#lesson-13)
* _21-10-2026_ - [Lesson 14 - Spring Controller life-cycle; Dependencies; Beans; Interceptors; Servlet API;](#lesson-14)
* _27-10-2026_ - [Lesson 15 - Review IoC and DI; Review Pipeline; MessageConverter;](#lesson-15)
* _28-10-2026_ - [Lesson 16 - Organising backend software](#lesson-16)
* _03-11-2026_ - [Lesson 17 - Tests Environment; Docker;](#lesson-17)
* _04-11-2026_ - [Lesson 18 - Tests; Authentication Pipeline](#lesson-18)
* _10-11-2026_ - [Lesson 19 - Server-sent events](#lesson-19)
* _11-11-2026_ - [Lesson 20 -  JavaScript EventSource API for SSE; Manage SSE at Backend;](#lesson-20)
* _17-11-2026_ - Lesson 21 - Assignment 02 - Discussions
* _18-11-2026_ - Lesson 22 - Assignment 02 - Discussions
* _24-11-2026_ - [Lesson 23 - Cookies; CORS;](#lesson-23)
* _25-11-2026_ - [Lesson 24 - Reverse-Proxy; Nginx, Deployment and Load Balancing;](#lesson-24)
* _01-12-2026_ - [Lesson 25 - PostgreSQL Pub/Sub; Multi-node SSE;](#lesson-25)
* _02-12-2026_ - Lesson 26 - Final Project - Q&A and progress review
* _08-12-2026_ - [Lesson 27 - Protected Routes; React Forms; Playwright Tests;](#lesson-27)
* _09-12-2026_ - Lesson 28 - Final Project - Q&A and progress review

***

## <a name="lesson-01">Lesson 01 - DAW intro and distinguish from IPW and LS</a>

* SSR `!=` CSR
* IPW uses SSR (Server Side Rendering)
* LS uses CSR (Client Side Rendering)
* CSR `=>` JavaScript + `fetch` API
  * FrontEnd with partial updates:
    * Example appending HTML fragment to an HTML page
* FrontEnd (1st half of semester):
  * React library and TypeScript programming language
  * Vite build tool
* BackEnd with Spring Framework (2nd half of semester):
  * Equivalent do Express in IPW but with different **approach** and tech (JVM)
  * Spring may be used with an HTTP Server such as jetty, Tomcat, or other

## <a name="lesson-02">Lesson 02 - Browser as JS host; Vite; TypeScript</a>

* HTML tag `script` to embed or refer to JavaScript code.
* Without modules support:
  - No isolation between different JS files
  - Declarations visible in global scope
* `<script type="module" ...` - causes the code to be treated as an **ES module**:
  - The processing of the script contents is **_deferred_**
  - That module **may import other ES modules** => HTTP request to that resource.
  - **No pollution of the shared global scope**.
* Comparing dependency resolution on Node _vs_ Browser--HTTP server
***
* The motivation for an application build step:
  - transforming the **source files** into the **resources** provided to the browser.
* **Bundling** may include:
  - **reduction of the HTTP requests** needed to load the script resources.
  - Minification - reduction of the script size.
  - "_transpiling_" (Source-to-source compiler):
    - translate different language on the source files, namely TypeScript.
    - translate unsupported Browser features, e.g. Common JS.
***
* Vite - Modules in two categories: 
  * Dependencies are mostly plain JavaScript that do not change often. e.g. React, Lodash, etc
  * Source-code - non-plain JavaScript. e.g. JSX, CSS, etc
* Vite dev server. Run with: `npx vite`
  * Modules served via standard ESM
  * **Hot Module Replacement (HMR)**
  * Source code module requests are made conditional, i.e. `304 Not Modified`
  * Dependency module requests are strongly cached, i.e. `Cache-Control: max-age=31536000`
* Build command that bundles your code: `npx vite build`
***
* TypeScript type system.
* Primitive types: `string`, `number`, and `boolean`.
* Type `any`
* Object types.
* Optional properties - `<prop name>?:...`
* [**Structural Type** System](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html):
  * "_type checking focuses on the **shape** that values have._"
* **Type alias** - a name for any type. Syntax: `type <name> = ...`
* Unions, discriminated unions, and type narrowing.
* Generics
* Arrays
* See: [TypeScript for JavaScript Programmers](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html)

## <a name="lesson-03">Lesson 03 - React Intro; React and ReactDom API; JSX;</a>

* **GUI** development approaches: From **_Imperative_** to **_Declarative_**:
  * Imperative e.g. AWT, Windows Forms, GWT, others
  * Declarative e.g. React, Jetpack Compose, Flutter, others
* **React approach**:
  * **GUI** = **Tree**
  * State is **Immutable**
  * life-cycle: S1 `->` S2 `->` ...  `->` SN
  * _f(model) => Tree_
* Frontend Dev Environment:
  * **Dev dependencies**: Vite, _Typecript_, _React_ and _React DOM_
  * **HTTP server in Dev env**: `npx vite`
* React and ReactDom API
* **Virtual Tree != DOM Tree**
* **JSX**:
  * Syntax extension for JavaScript that lets you write HTML-like markup within JavaScript
  * Like a _web template_ syntax WITHOUT the need of special control flow dialects like `#each`, `:each`, and others

## <a name="lesson-04">Lesson 04 - Reconciliation; React Components;</a>

* **Reconciliation**: _Virtual Tree_ `=>` _DOM Tree_
  * "_React can decide exactly which components in the tree need re-rendering and skip over the ones that don’t._"
* **Defining components** and creating elements using components.
* **React Components** as _pure_ functions: 
  * **Idempotent** – the same result for the same inputs
  * No side effects
  * **Does not mutate** non-local values:
* **React Components**: 
  * **Never call** component functions directly:
     * `<Item key={it} label={it}></Item>` `=>` `React.createElement(Item, { key: it, ...`
     * NOTE: `Item` != `Item()` - `Item` is NOT being invoked.
  * **Don’t call** them as regular functions.
  * Components should **only be used in JSX**.
  * **React should call it**.
* Passing properties JSX to React Component
* Passing nested JSX like as component’s `children` prop.

## <a name="lesson-05">Lesson 05 - State and React Hooks</a>

* "_Components need to "remember" things_"
* **State** `=>` "_A Component's Memory_"
* How to manage **State** in **Functional Components**?
  - Global State?? **AVOID** **mutable** global state  
  - Instance Fields?? **NO** Gui components through classes definition
  - Closures?? **NO** adequate isolation
* **DON'T DO THIS**:
```js
let count = 0
function Counter({}) {
  return (
    <div>
      <button onClick={() => {count++; root.render((<Counter/>))}}>
        +
      </button>
  ...
```
* **Hooks**: special functions ONLY available while React is rendering
* _let you “hook into” different **React features**_.
* You “use” React features at the top of your component, similar to how you “import” modules at the top of your file.
* E.g. `useState`, you are telling React that you want this component to **remember something**.
* **WITHOUT a conditional order** between several uses of `useSate()`!!!!
* Hooks rely on a **stable call order** on every **render** of the same component.
* `useState` gives you an array containing 2 values:
  - The state variable with the value you stored.
  - The state setter function .
    * `=>` trigger React to render the component again.
* State is **ISOLATED** and **PRIVATE** 
* **If you render the same component twice, each copy will have completely isolated state!**
* State is **fully private** to the component declaring it.

## <a name="lesson-06">Lesson 06 - Effects;</a>

* REMEMBER: **React Components** as _pure_ functions: 
  * **Idempotent** – the same result for the same inputs
  * **Does not mutate** non-local values:
  * **No** side effects
* **DON'T DO THIS**: Example of a recursive loop caused by **improper use of side effects**:
```js
function FetchAndShow({uri}: {uri: string}) {
    const [respBody, setRespBody] = React.useState("")
    fetch(uri) /* DON'T DO THIS!!!! */
        .then(resp => resp.text())
        .then(body => setRespBody(body) /* Runs after rendering is complete */ )
    return (...)
}
```
* **Infinite recursion**: _render_ `->` `FetchAndShow()` `->` `fetch` `->` _render_
  completion  -> `fetch` completion `->` `setRespBody` `->` _render_ `->`
  `FetchAndShow()` `->` `fetch` `->` _render_ completion  -> `fetch` completion
  `->` `setRespBody` `->` _render_ `->` **...**
***
* **Effects** - Run after render.
* `useEffect(callback, [dependency, ...])` - **schedule an effect**
* **effect dependencies**:
  * array of values;
  * if present, effect will only activate if the values in the list change.
* `useEffect(() => { ... return Cleanup Function },  [dependency, ...])`
* **Cleanup Function**
  * called if a component is Unmounted.
  * called each time before the Effect runs again.
* Some operations, such as fetch, cannot be easily canceled: 
  * In that case, we may choose to cancel subsequent UI updates.

## <a name="lesson-07">Lesson 07 - useRef; Modelling Typed State; Reducer;</a>

* **`useRef`**: a React Hook that lets a component **remember a value between renders WITHOUT causing a re-render when that value changes**.
* `useRef(initialValue)` gives you an **object**:
  - `{ current: initialValue }`
* You access/change the stored value through `.current`:
  - `ref.current`
  - `ref.current = newValue`
* **Changing `ref.current` does NOT trigger a re-render!**
* The ref object itself keeps the **same identity between renders**.
* Common uses:
  - Store information that **doesn't affect rendering**.
  - Keep values such as IDs, timers, counters, or previous values.
* **`useState` vs `useRef`:**
  - `useState` → changing it **triggers a re-render**.
  - `useRef` → changing `.current` **does NOT trigger a re-render**.
***
* `FetchAndShow` example with countdown.
***
* `const [state, dispatch]: useReducer(reduce, { <Initial State> })`
* React Component `=>` `dispatch(<instance of Action>)`
* Custom implementation of an equivalent useReducer:
```ts
function useReducer<T, A>(
  reduce: (state: T, action: A) => T,
  init: T
): [T, (action: A) => void] {
  const [current, updateState] = useState<T>(init);

  function dispatch(action: A) {
    updateState(current => reduce(current, action));
  }
  return [current, dispatch];
}
```

## <a name="lesson-08">Lesson 08 - useContext</a>

* The **_context_** concept in React.
* React Context API:
  - **Definition**:  
    1. Define the type of context `T`, e.g. `Theme`
    1. `createContext<T>(defaultValue: T): Context<T>`
       * creates a [context](https://react.dev/learn/passing-data-deeply-with-context) of `T` that components can provide or read.:
       * e.g. `const ThemeContext: Context<Theme> = createContext<Theme>("light");`
    1. `ThemeContext`: A React component that can be used in JSX to **provide** the context value to its **descendant components**.
  - **Provider**:  
    - Supplies a value to its **descendants** via the component, e.g. `<ThemeContext value={...}>` used in JSX.  
  - **Consumers**:  
    - Components that are **descendants** of the `Provider` and access the context value.  
    - Use the `useContext(Context<T>): T` hook to consume the provided context value.  

## <a name="lesson-12">Lesson 12 - Client-Side Routing; History API; React Router;</a>

* Client-side routing: navigation between different application pages WITHOUT requiring a full page reload.
  - Updates the browser's URL.
  - Integrates with the browser's back and forward navigation.
  - Enables deep linking to specific parts of the application.
* Browser History API: provides access to the browser's session history through the global `history` object.
  - `history.back()` / `history.forward()` / `history.go(n)` → navigate through session history.
  - `history.pushState(state, "", url)` → adds a new history entry and updates the URL WITHOUT performing an HTTP request.
  - `history.replaceState(state, "", url)` → replaces the current history entry.
  - `history.state` → retrieves the state associated with the current entry.
* `popstate` event:
  - Fired when navigating through session history (e.g. back/forward).
  - NOT fired by `pushState` or `replaceState`.
* Deep linking in Single-Page Applications (SPAs):
  - Allows direct access to application routes, e.g. `/repos/1`.
  - The server must return `index.html` for application routes, allowing the client to render the corresponding page.
  - Vite development server provides this behavior by default.
* React Router: a third-party library for client-side routing in React applications.
  - Installation: `npm install react-router`
  - `createBrowserRouter(routes)` → creates a router from route definitions.
  - `<RouterProvider router={router} />` → integrates the router into the React application.
  - Routes associate URL paths with React elements or components:
    - `element: <SomeComponent />`
    - `Component: SomeComponent`
* Navigation:
  - `<a href="/path">` → performs a normal browser navigation, reloading the application.
  - `<Link to="/path">` → performs client-side navigation WITHOUT reloading the application.
  - Both support browser back/forward navigation.
* Dynamic routes:
  - `path: "/repos/:id"` → defines a route with a variable path segment.
  - `useParams()` → retrieves route parameters, e.g. `const { id } = useParams()`.
* Programmatic navigation:
  - `useNavigate()` → returns a function to navigate programmatically.
  - `navigate("/", { replace: true })` → navigates to `/`, replacing the current history entry.
  - `useLocation()` → retrieves information about the current location, e.g. `location.pathname`.
  - `path: "/*"` → fallback route for paths not matched by more specific routes.
* Nested routes:
  - `children` → defines routes nested inside a parent route.
  - `<Outlet />` → placeholder where the matched child component is rendered.
  - Child paths are relative to their parent, e.g. `child1` under `/main` corresponds to `/main/child1`.
  - `<Link to="child1">` → supports relative navigation.
  - `index: true` → defines the default child route when the parent path is matched exactly.

## <a name="lesson-13">Lesson 13 - Spring MVC;</a>

* **HTTP Servers vs Web Frameworks**:
  - HTTP Servers: Undertow, Tomcat, Jetty, etc.
  - Web Frameworks: Express, http4k, Spring MVC, etc.
* **Comparing Web Frameworks** in terms of:
  - Execution environment and programming language.
  - I/O model: blocking vs non-blocking.

| Architecture                | Characteristics | Examples |
| --------------------------- | --------------- | -------- |
| **Single-threaded** event loop  | **One thread** processes events for **many** requests. Requires non-blocking I/O. | Node.js / Express, Vert.x                      |
| Event-driven / asynchronous | Request processing may **move between threads**. (Requests can suspend and resume without blocking a thread)  | Spring WebFlux, Ktor*                           |
| **Thread-per-request**          | **Each request** is processed by **the same thread** throughout its lifecycle. Typically using blocking I/O. | Spring MVC, http4k Core*  |

(*) - depending on backend
***
* **Request processing pipeline**:
  - Intermediate processing stages for common tasks, e.g. middleware and interceptors.
  - Route-specific request handlers.
* **Spring MVC Controllers vs Express Routes**:
  - Differences between Spring MVC controllers and Express route handlers.
  - `@RestController` and `@GetMapping` annotations.
***
* **Development environment**:
  - Gradle build system.
  - Multi-module project structure.
  - Ktlint for Kotlin code formatting and linting.
  - [Spring Initializr](https://start.spring.io/) for project generation.
  - Spring Web dependency (**NOT** Spring Reactive Web).
* **Gradle project setup and build**:
  - Review of the Gradle Wrapper.
  - Review of `build.gradle.kts`.
  - Analysis of project dependencies.
  - Building the Spring project and running the generated `jar`.
***
* **HTTP content negotiation**:
  - `Content-Type` response header → identifies the media type of the response body.
  - `Accept` request header → indicates the media types accepted by the client.
  - [Content negotiation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Content_negotiation).

## <a name="lesson-14">Lesson 14 - Spring Controller life-cycle; Dependencies; Beans; Interceptors; Servlet API;</a>

* `ExampleController ` `---->` `GreetingsService ` (interface)
* `ExampleController ` has a **dependency** of `GreetingsService` (interface):
  * We need an instance of a class compatible with `GreetingsService` to 
  instantiate `ExampleController`
* Spring has to resolve the **dependency**.
* How Spring instantiates `ExampleController`?
  * ERROR: `Parameter 0 of constructor in ExampleController required a bean of type 'GreetingsService' that could not be found.`
* Class implementing `GreetingsService` must have the `@Component` annotation.
* Classpath scanning and managed components - `@Component`
***
* `HandlerInterceptor` extensibility point to obtain information about the used
  controller and handler.
* Register the interceptor in the config class implementing `WebMvcConfigurer`
  and use the `addInterceptors` method from this interface.
* `setAttribute` and `getAttribute` methods from `HttpServletRequest` as a way
  of communicating information along the pipeline.
***
* HTTP servlet API: `HttpServlet` and `HttpFilter`
  * `HttpServlet`: `doGet(HttpServletRequest, HttpServletResponse)`
  * `HttpFilter`: `doFilter(HttpServletRequest, HttpServletResponse, FilterChain)`
* [Servlet Container](https://jakarta.ee/specifications/servlet/6.0/jakarta-servlet-spec-6.0#what-is-a-servlet-container):
  * implements and manages instances of `HttpServletRequest`, `HttpServletResponse`, `FilterChain`.
  * "_contains and manages **servlets** through their lifecycle._"
  *  e.g. Jetty, Tomcat, etc
* Servlet and Filter Pipeline
* E.g. running `ExampleServlet` and `ExampleFilter`on Tomcat or Jetty
* Using an `HttpFilter` in Spring.
***
* Spring - Servlets:
```mermaid
classDiagram
    direction LR

    class Servlet {
        <<interface>>
        +init(ServletConfig)
        +service(ServletRequest, ServletResponse)
        +destroy()
    }

    class HttpServlet {
        +service(HttpServletRequest, HttpServletResponse)
        #doGet(request, response)
        #doPost(request, response)
    }

    class FrameworkServlet {
        <<abstract>>
        #processRequest(request, response)
    }

    class DispatcherServlet {
        -handlerMappings
        -handlerAdapters
        -handlerExceptionResolvers
        -doDispatch(request, response)
    }

    class HandlerMapping {
        <<interface>>
        +getHandler(request)
    }

    class RequestMappingHandlerMapping {
        +getHandlerInternal(request)
    }

    class HandlerExecutionChain {
        -handler
        -interceptors
    }

    class HandlerInterceptor {
        <<interface>>
        +preHandle()
        +postHandle()
        +afterCompletion()
    }

    class HandlerMethod {
        -bean
        -method
    }

    class AnnotatedController {
        <<@Controller / @RestController>>
        +handleRequest()
        +otherMappedMethods()
    }

    Servlet <|.. HttpServlet
    HttpServlet <|-- FrameworkServlet
    FrameworkServlet <|-- DispatcherServlet

    DispatcherServlet --> HandlerMapping : 1..N mappings
    HandlerMapping <|.. RequestMappingHandlerMapping
    RequestMappingHandlerMapping --> HandlerExecutionChain : selects handler
    HandlerExecutionChain o-- HandlerInterceptor : 0..N interceptors
    HandlerExecutionChain o-- HandlerMethod : selected handler
    HandlerMethod --> AnnotatedController : references bean
```
***
* `@PathVariable` - Binding path variables to arguments.
* `@RequestParam` - Binding query string values to arguments (Nullable for optional).
* `@RequestBody` - Binding HTTP request body in JSON to an argument.
***
* `WebMvcConfigurer` - configure Argument Resolvers and Message Converters
  * `HandlerMethodArgumentResolver`
  * `AbstractGenericHttpMessageConverter` => Processing the HTTP body (request and/or response).
* _Filters_ -> `DispatcherServlet` -> _Interceptors_ -> Arg resolution | Return value handling -> _Handlers_
* `HandlerMethod` - represents a Spring handler in a Controller instance.

## <a name="lesson-15">Lesson 15 - Review IoC and DI; Review Pipeline; MessageConverter</a>

* Review IoC and DI;
***
* [Bean Validation](https://beanvalidation.org) - "_Express validation rules in
  a standardized way using annotation-based constraints_"
* Dependency => `spring-boot-starter-validation` => `@Valid` 
***
* **Bean** - "_an object that is instantiated, assembled, and managed by a **Spring container**_".
* Bean Scopes:
  * _singleton_ - (Default) a single object instance for each Spring IoC container.
  * _prototype_ - any number of object instances.
* E.g. `context.registerBean(MovieLister::class.java, BeanDefinitionCustomizer { it.scope = SCOPE_PROTOTYPE })`
* JSR-330 standard annotations (Dependency Injection) and Jakarta Dependency Injection API
* `@Named` `<=>` spring `@Component`
* Classpath scanning and managed components:
  * `ctx.scan("pt.isel")`
  * `ctx.refresh()`
* Context configuration with Profiles
* `@Profile`- associate a Bean or configuration to a Profile
* Profiles and active profile, e.g. `ctx.environment.setActiveProfiles("viaFile")`
***
* Built-in return value handling in Spring: String and JSON
* `AbstractGenericHttpMessageConverter<T>`:
  * `T` - the converted object type
***
* Use `HttpServletRequest.setAttribute()` and `getAttribute()` to pass data
  along the request-processing pipeline.
* DO NOT use global static fields with auxiliary `Map` collections to associate
  requests with data.

## <a name="lesson-16">Lesson 16 - Organising backend software; Authentication Pipeline;</a>

* Organising Backend in multi-module project.
* Why a **Service**?
* **Service** `-->` **Domain** `<--` **Repository**
* Different implementations of Repository: JDBI, JPA, other.
* **Domain model**:
  * **immutable**;
  * **no side-effects**;
  * has no **dependencies** on Service or Repository.
* Design Approaches: Top-Down (UI-First) vs. Bottom-Up (DB/ER-First)

## <a name="lesson-17">Lesson 17 - Tests Environment; Docker;</a>

* `repository-jdbi` folders:
  * `/src/sql` contains `create-schema.sql`
  * `/docker` contains docker file `Dockerfile-db-test` to build a Docker image to run Postgres.
  * `/docker/scripts/wait-for-postgres.sh` - checks when PostgreSQL is running and ready to accept connections.
* `Dockerfile` `<---` `Image` `<---*` `Container`:
  * **Dockerfile**: contains instructions for _building_ a Docker image.
  * **Image**: read-only _template_ used to create containers.
  * **Container**: _isolated_ execution environment that packages an application and its dependencies.
* "_The same way that **processes** are created from **executable** files, **containers** are created from container **images**._"
***
* Make the **Gradle test** task dependent on **Docker Compose** to manage the PostgreSQL **container lifecycle**.
* **Docker Compose** tool for running multi-container Docker applications:
  * **Service**: Represents a single container, e.g. `db-tests`
  * `docker compose.yml` - configuration file.
  * `docker compose up` - start the application by creating and starting all services.
  * `docker compose down` - stops and removes containers.
***
```mermaid
flowchart LR
    subgraph HOST["HOST MACHINE"]
        A["Gradle<br/>dbTestsUp OR dbTestWait"]
        B["Docker Compose<br/>docker compose up"]
        C["Dockerfile<br/>COPY ./tests/scripts/wait-for-postgres.sh<br/>/app/wait-for-postgres.sh"]
        A --> B --> C
    end

    subgraph DOCKER["DOCKER"]
        D["Build Docker Image"]
        E["Start Container<br/>db-tests"]
        F["Execute<br/>wait-for-postgres.sh"]
        G{"Is PostgreSQL<br/>accepting connections?"}
        H["Wait and retry"]
        I["PostgreSQL is READY!<br/>Continue execution"]

        D --> E --> F --> G
        G -->|No| H
        H --> G
        G -->|Yes| I
    end

    C --> D

    style A fill:#dbeafe,stroke:#2563eb,color:#111827
    style B fill:#dbeafe,stroke:#2563eb,color:#111827
    style C fill:#dbeafe,stroke:#2563eb,color:#111827
    style D fill:#e0e7ff,stroke:#4f46e5,color:#111827
    style E fill:#e0e7ff,stroke:#4f46e5,color:#111827
    style F fill:#fef3c7,stroke:#d97706,color:#111827
    style G fill:#fef3c7,stroke:#d97706,color:#111827
    style H fill:#fee2e2,stroke:#dc2626,color:#111827
    style I fill:#dcfce7,stroke:#16a34a,color:#111827
```
***
1. Gradle executes `dbTestsUp` or `dbTestWait`.
2. Gradle invokes `docker compose up`.
3. Docker Compose builds the `db-tests` image using its Dockerfile.
4. The Dockerfile copies `./tests/scripts/wait-for-postgres.sh` from the host into the image.
5. Docker starts the `db-tests` container.
6. The container executes `wait-for-postgres.sh`.
7. The script actively checks PostgreSQL availability, repeatedly waiting and retrying until PostgreSQL accepts connections.
8. Once PostgreSQL is ready, the script exits successfully.
***
**Possible conflicts and errors**:
- **Line endings in `wait-for-postgres.sh`**:
  - Be careful when opening the file in an editor (e.g. IntelliJ), as it may automatically convert line endings from **LF to CRLF**.
  - This can cause the script to fail or become unrecognized when executed on Linux.
- **PostgreSQL port conflict**:
  - A PostgreSQL instance running on the host may use the same port as the container.
  - Ensure that the PostgreSQL service on the host is stopped or disabled to avoid port conflicts.


## <a name="lesson-18">Lesson 18 - Tests; Authentication Pipeline;</a>

* Distinguish between **Unit** and **Integration** tests.
  * Testing Web Controllers
  * Run **Integration tests** against a real HTTP server.
  * Use **`WebTestClient`** for a programmatic API to send HTTP requests and assert responses.
***
* SignUp; Login; Authentication Tokens;</a>
* Authentication flow:
  1. &#128100; `-- username/password -------------->` login `-->` token
  2. &#128100; `-- Authorization: Bearer <token> -->` _validate_; _find user_; ...
  3. &#128100; `-- Authorization: ...` ...
* Bearer authentication scheme
* `TokenEncoder`:
  * takes a token and produces a _validation information_ that can be stored in the database.
  * the token should be hard to compute from this information, but easy to validate.
* Configurations: TTL and maximum number of tokens per user.
* HTTP pipeline:
  1. **`AuthenticationInterceptor`**:
     1. Checks if the handler requires authentication.
     2. If so, verifies the token and retrieves the associated user.
     3. Add an `AuthenticatedUser` object to the request attributes.
  2. **`AuthenticatedUserArgumentResolver`**
     1. Applied to handlers with an `AuthenticatedUser` argument.
     2. Retrieves the `AuthenticatedUser` object from the request attributes.
***
***
*  Exceptions are **not** Domain Errors
   * Designed for **exceptional and unrecoverable conditions** (e.g., I/O failure, out-of-memory, unexpected runtime faults).
   * **Lack expressiveness** – callers cannot see potential failures in the function’s signature.
   * **Lack compile-time guarantees** – errors are only discovered at runtime.
   * **Lack performance** – throwing/catching involves stack unwinding and stack-trace creation.
* `Either<L, R>` – Strongly-Typed Representation of Failure
  * Represents a computation that can result in either a **success** (`R`) or a **failure** (`L`).
  * **Type-safe and explicit** – the function’s signature documents all possible outcomes.
  * **Forces the caller to handle both cases** (`error` or `value`) at compile time.
  * **Efficient** – just a data object, no stack unwinding.
  * **Well-suited for domain-level and validation errors** that are part of normal application flow.
***
* **Controller** should handle all types of `Failure` (i.e. `Either.Left`) returned by a **Service**.
* [RFC 7807 - Problem Details for HTTP APIs](https://datatracker.ietf.org/doc/html/rfc7807)
* Auxiliary sealed class `Problem` to manage `application/problem+json` responses.
***
***
* Manage Database **connections** and **transactions**;
* `TransactionManager` `---new-->` `Transaction` `--uses/new-->*` `Repository`
```kotlin
/**
 * block > operations using the repositories provided by a Transaction, 
 * e.g. createUser:
 * 1. repoUsers.findByEmail(email) // return Failure if already exist
 * 2. repoUsers.createUser(name, email, kind)
 */
interface TransactionManager { fun <R> run(block: Transaction.() -> R) : R }
```
* `TransactionManager` life-cycle managed by DI/IoC container
* `Transaction` life-cycle **out of the scope** of the DI/IoC container (managed by a `TransactionManager`).
***
* JDBI (Java Database Interface) - high-level library that simplifies JDBC interactions.
* JDBI `Handle` - connection wrapper that manages database interaction and lifecycle.
* `repository-jdbi` - `TransactionManager` on `run(block)`:
  1. manages an `Handle` per `Transaction`;
  2. a `Transaction` instantiates repositories with given `Handle`.

## <a name="lesson-19">Lesson 19 - Server-sent events</a>

* Using client established connections to send server initiated events.
* Sending events in the context of an **unfinished** response.
* The [**Server-sent Events** specification](https://html.spec.whatwg.org/multipage/server-sent-events.html), namely its media-type: `text/event-stream`
* `Last-Event-ID` HTTP request header and the `EventSource` object reestablishing the connection.
* Keep Alive ~ comment line (one starting with a `:` character)

## <a name="lesson-20">Lesson 20 -  JavaScript EventSource API for SSE; Manage SSE at Backend;</a>

* JavaScript `EventSource` API.
* `new EventSource(url)` and listen to events.
* Manage `EventSource` in React `useEffect()`
* Auto-reconnect handled by the browser with optional `Last-Event-ID` resume.
***
* `ChatController` with SSE to broadcast messages and Service to manage SSE:
<a href="http://yuml.me/preview/17d4d169">
  <img height="300" src="http://yuml.me/17d4d169.svg">
</a>

## <a name="lesson-23">Lesson 23 - Cookies; CORS; Reverse-Proxy;</a>

* **Origin**:  combination of a _scheme_ (e.g. HTTP or HTTPS), a _hostname_, and a _port_.
* **CORS** - [cross origin resource sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
* A server returning `Access-Control-Allow-Origin: *` means that the resource can be accessed by any ORIGIN.
* Using the VITE dev server to proxy requests to the HTTP API, as a way to avoid cross-origin requests.
```js
export default defineConfig({
  // Server configuration for the Vite development server
  server: {
    // Proxy configuration - redirects API requests during development
    // This solves CORS issues by making the frontend and backend appear to be on the same origin
    proxy: {
      // Any request starting with '/api' will be proxied
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
      },
    },
  },
})
```
***
* Using **Cookies** for storing and transporting authentication tokens.
* Comparison between **Cookie** usage and the `Authorization` header with explicit storage.
* `Set-Cookie` attributes:
  * The `httpOnly` attribute and the protection against XSS attacks.
  * The `SameSite` attribute and the protection against CSRF attacks.
  * The `secure` attribute.

## <a name="lesson-24">Lesson 24 - Nginx, Deployment and Load Balancing;</a>

* Docker each container gets a unique hostname that assigns it the possibility of being identified within the Docker network.
* Load balancing
* Improving performance via horizontal scaling.
* High availability by using multiple nodes.
* Balancing policies, such as "round-robin".
* Retry policies.
* Example:
```
+--------+     +------------------+     +------------------+     +----------------+
| CLIENT |---->| NGINX :8080      |---->| jvm-static       |---->| ttt-jvm-1      |
|        |     |                  |     |                  |     | :8081          |
+--------+     +------------------+     +------------------+     +----------------+
                                              |                 +----------------+
                                              +---------------->| ttt-jvm-2      |
                                                                | :8082          |
                                                                +----------------+


+--------+     +------------------+     +------------------+     +----------------+
| CLIENT |---->| NGINX :8088      |---->| jvm-dynamic      |---->| ttt-jvm-dynamic|
|        |     |                  |     |                  |     | :8080          |
+--------+     +------------------+     +------------------+     +----------------+
```

## <a name="lesson-25">Lesson 25 - PostgreSQL Pub/Sub; Multi-node SSE;</a>

* Using PostgreSQL `LISTEN` and `NOTIFY` to broadcast events between backend nodes.
* Transaction-aware notifications: delivered after `COMMIT` and discarded on `ROLLBACK`.
* Using an `AFTER INSERT` trigger to publish a notification when a chat message is stored.
* Notifications are ephemeral; offline subscribers do not receive past notifications.
* Integrating PostgreSQL pub/sub with Spring SSE:
  * `ChatController` delegates listening and sending to `ChatService`.
  * `ChatService` stores messages through a transaction and broadcasts received events to its local SSE emitters.
  * Each backend node keeps a dedicated PostgreSQL connection listening for notifications.
  * A background listener forwards notifications to the service; shutdown closes the subscription.
* Using a repository abstraction for storing chat messages and subscribing to them, keeping PostgreSQL-specific details out of the service layer.
* Persisting messages in PostgreSQL provides globally generated event IDs across nodes.

## <a name="lesson-27">Lesson 27 - Protected Routes; React Forms; Playwright Tests;</a>

* **React Router APIs** used by the application:
  * `createBrowserRouter` defines the route hierarchy and `RouterProvider`
    connects the router to the React application.
  * `<Link>` provides client-side navigation; `<Outlet>` renders the matched
    child route inside the layout.
  * `<Navigate>` performs a redirect; 
  * `useLocation` reads the current router location.
* **Custom authentication and protected-route implementation**:
  * `AuthenticationContext` and `AuthenticationProvider` - The provider stores
    the username with React `useState` and supplies it to descendants.
  * The custom `useAuthentication` hook uses React `useContext` to read or
    update that state, and reports an error if used outside the provider.
  * `RequireAuthentication` is a custom component, not a React Router component.
    It checks the custom authentication context and uses React Router's
    `useLocation` and `<Navigate>` to redirect unauthenticated users.
  * The original location, including its pathname, query string, and hash, is
    passed as navigation state so `Login` can return to it after successful
    authentication; otherwise, `Login` redirects to `/`.
  * `Layout`, `User`, and `Login` are also application components. Client-side
    route protection does not replace server-side authorization.
* **Controlled login form**:
  * `Login` uses React's `useReducer` to model `editing`, `submitting`, and
    `redirect` states and to manage input changes, submission, and errors.
  * The inputs are controlled by reducer state, and the fieldset is disabled
    during submission.
  * On failed authentication, the username is preserved and the password is
    cleared.
* **Playwright end-to-end testing**:
  * The configuration starts the Vite development server and runs the test in
    Chromium.
  * The test uses accessible locators such as `getByRole` and `getByLabel` to
    exercise login and check form state and access to the protected page.
  * Playwright assertions wait for asynchronous UI states, such as the form
    becoming disabled and enabled again, without fixed delays.
  * The test expects `Invalid username or password`, while `Login` renders
    `invalid username or password`; the capitalization mismatch causes the text
    assertion to fail.
