# Function Composition

## Overview
Function composition is the process of combining small functions to create a larger function. The output of one function becomes the input of the next.

It helps break complex logic into reusable, testable transformations. It is especially useful for data processing, validation and functional programming.

## 1. Basic example
```js
const trim = text => text.trim();
const lowerCase = text => text.toLowerCase();
const normalize = text => lowerCase(trim(text));
normalize('  HELLO  '); // 'hello'
```
Each function performs one responsibility. The combined function performs both.

## 2. compose and pipe
Compose traditionally runs right to left:
```js
const compose = (...fns) => value =>
  fns.reduceRight((result, fn) => fn(result), value);

const double = n => n * 2;
const increment = n => n + 1;

compose(double, increment)(3); // 8
```
Execution: increment(3) = 4, then double(4) = 8.

Pipe runs left to right:
```js
const pipe = (...fns) => value =>
  fns.reduce((result, fn) => fn(result), value);

pipe(double, increment)(3); // 7
```
Execution: double(3) = 6, then increment(6) = 7.

These helpers support unary stages. With no functions, they return the input unchanged.

## 3. How does it work?
The reducer maintains an accumulated result. Each function receives that result and returns the value passed to the next function. The final accumulated value is returned.

```text
Input -> trim -> lowercase -> validate -> Output
```
The output type of each stage must be compatible with the next stage's input.

## 4. Supporting multiple initial arguments
```js
function pipeFrom(first, ...rest) {
  return (...args) =>
    rest.reduce((result, fn) => fn(result), first(...args));
}
const add = (a, b) => a + b;
const double = n => n * 2;
pipeFrom(add, double)(2, 3); // 10
```
The first stage accepts multiple arguments; later stages receive one result.

## 5. Async composition
A synchronous pipe does not automatically await promises.

```js
const pipeAsync = (...fns) => input =>
  fns.reduce(
    (promise, fn) => promise.then(fn),
    Promise.resolve(input)
  );

const fetchUser = async id => {
  const response = await fetch(`/api/users/${id}`);
  if (!response.ok) throw new Error('Request failed');
  return response.json();
};
const getName = user => user.name;
const normalize = name => name.trim().toLowerCase();

const getNormalizedName = pipeAsync(fetchUser, getName, normalize);
// await getNormalizedName(1)
```
Each stage waits for the previous stage. Rejections propagate unless handled. Independent asynchronous operations may be better executed in parallel with Promise.all.

## 6. Practical frontend example: dashboard data
```js
const activeOnly = users => users.filter(user => user.active);
const sortByName = users =>
  [...users].sort((a, b) => a.name.localeCompare(b.name));
const toOptions = users =>
  users.map(user => ({ label: user.name, value: user.id }));

const buildOptions = pipe(activeOnly, sortByName, toOptions);
```
This separates filtering, sorting and presentation formatting. Each stage can be tested independently.

## 7. Composition with currying
```js
const filterBy = predicate => items => items.filter(predicate);
const mapBy = transform => items => items.map(transform);

const getActiveNames = pipe(
  filterBy(user => user.active),
  mapBy(user => user.name)
);
```
Currying allows us to configure functions before composing them into a pipeline.

## 8. React composition vs function composition
React component composition combines components using children, props or slots.
```jsx
function Card({ children }) {
  return <section className="card">{children}</section>;
}
```
This is related to the general idea of combining small units, but it is not the same as mathematical function composition.

## Comparison
| compose | pipe |
|---|---|
| Right to left | Left to right |
| reduceRight | reduce |
| Similar to f(g(x)) | Similar to sequential processing |

## Important Points to Remember
- Composition is easiest to reason about with pure functions.
- Composition itself does not guarantee purity.
- Execution order matters; functions are not generally commutative.
- Synchronous composition does not automatically handle promises.
- A pipeline can allocate intermediate arrays and objects.
- Avoid overly abstract pipelines when direct code is clearer.
- In TypeScript, preserve compatible input/output types across stages.

## Common Follow-up Questions
**What is the difference between composition and currying?** Composition combines functions; currying changes how a function receives arguments.

**Why use reduceRight in compose?** It evaluates functions from the last supplied function to the first.

**Can we compose asynchronous functions?** Yes, by chaining promises or awaiting each stage.

**Must composed functions be pure?** No, but purity makes behavior easier to predict and test.

**What happens when a pipeline stage throws?** A synchronous pipeline stops and propagates the exception; a Promise-based pipeline rejects.

**What is the identity function?** `x => x`. Composing it with a compatible function leaves the result unchanged.
