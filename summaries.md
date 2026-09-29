**Lessons:**
* _08-09-2025_ - [Lesson 01 - DAW intro and distinguish from IPW and LS](#lesson-01)
* _09-09-2025_ - [Lesson 02 - Browser as JS host; Vite; TypeScript](#lesson-02)
* _15-09-2025_ - [Lesson 03 - React Intro; React and ReactDom API; JSX;](#lesson-03)
* _16-09-2025_ - [Lesson 04 - Reconciliation; React Components;](#lesson-04)
* _22-09-2025_ - [Lesson 05 - State and React Hooks](#lesson-05)
* _23-09-2025_ - [Lesson 06 - Effects;](#lesson-06)
* _29-09-2025_ - [Lesson 07 - useRef; Modelling Typed State; Reducer;](#lesson-07)
* _30-09-2025_ - [Lesson 08 - useContext](#lesson-08)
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


