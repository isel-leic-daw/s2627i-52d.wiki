**Lessons:**
* _08-09-2025_ - [Lesson 01 - DAW intro and distinguish from IPW and LS](#lesson-01)
* _09-09-2025_ - [Lesson 02 - Browser as JS host; Vite; TypeScript](#lesson-02)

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
