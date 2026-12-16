# Action Verbs for Function Names: A Reference Guide

A guide to choosing the most accurate verb when naming functions. Verbs are grouped by **intent**. Each entry has a definition, typical examples, and notes on how it differs from its neighbors.

**How to use this guide:** Decide what the function _does to the world_ (reads, writes, checks, converts, reacts). Find that group, then use the "Choosing between" notes to pick the verb whose promises match your function's behavior.

## Contents

1. [Retrieving / Fetching](#1-retrieving--fetching)
2. [Creating / Updating / Deleting](#2-creating--updating--deleting)
3. [Validating / Checking](#3-validating--checking)
4. [Transforming / Formatting](#4-transforming--formatting)
5. [Computing / Calculating](#5-computing--calculating)
6. [Searching / Filtering / Selecting](#6-searching--filtering--selecting)
7. [Handling Side Effects / Events](#7-handling-side-effects--events)
8. [Lifecycle / Resource Management](#8-lifecycle--resource-management)
9. [Quick Decision Cheatsheet](#9-quick-decision-cheatsheet)
10. [General Naming Principles](#10-general-naming-principles)

---

## 1. Retrieving / Fetching

These verbs return data that already exists somewhere. The main distinction is **where the data comes from** and **how expensive** the call is.

| Verb       | Definition                                                                                                                                             | Typical examples                                           |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| `get`      | Return a value that is readily available (a field, a cached value, an in-memory lookup). Implies cheap and usually synchronous.                        | `getName()`, `getUserFromCache(id)`, `getConfigValue(key)` |
| `fetch`    | Retrieve data from a remote or slow source (network, database, external service). Implies I/O, latency, and possible failure. Usually async.           | `fetchUserById(id)`, `fetchOrders()`, `fetchWeather(city)` |
| `load`     | Read data from storage into memory, often a local source such as disk or a bundled resource. Often populates state rather than just returning a value. | `loadSettings()`, `loadImage(path)`, `loadPlugins()`       |
| `read`     | Consume raw data from a stream, file, or buffer. Low-level, with no interpretation.                                                                    | `readFile(path)`, `readBytes(stream, n)`, `readLine()`     |
| `retrieve` | Formal synonym for `fetch` or `get`. Often used for lookups from a repository or store. Prefer `get` or `fetch` unless your codebase already uses it.  | `retrieveRecord(key)`, `retrieveSecret(name)`              |
| `find`     | Look for something that **may not exist**. Returns a result or "nothing" (`null`, `Optional`, `undefined`).                                            | `findUserByEmail(email)`, `findFirstMatch(list, fn)`       |
| `lookup`   | Resolve a key to a value in a table, map, registry, or index.                                                                                          | `lookupHostname(ip)`, `lookupPermission(role)`             |
| `query`    | Ask a structured data source a question, usually with criteria.                                                                                        | `queryOrdersByStatus(status)`, `queryLogs(filter)`         |
| `list`     | Return a collection of items, often paginated.                                                                                                         | `listUsers(page)`, `listFiles(dir)`                        |
| `resolve`  | Turn a reference, name, or path into its concrete target.                                                                                              | `resolvePath(rel)`, `resolveDependency(name)`              |
| `extract`  | Pull a portion out of a larger structure.                                                                                                              | `extractDomain(url)`, `extractTextFromPdf(file)`           |
| `pull`     | Retrieve changes from a remote source and integrate them.                                                                                              | `pullLatestChanges()`, `pullMessagesFromQueue()`           |

### Choosing between: `get` vs. `fetch` vs. `load` vs. `read`

- **`get`** means _"it's right here."_ The caller should assume it's cheap, with no surprises or network calls. If a getter does I/O, the name is misleading.
- **`fetch`** means _"go and bring it back, and it might fail or take a while."_ It signals a remote source and is a natural fit for `async` and error handling.
- **`load`** means _"bring it into memory so it can be used."_ It is common for local or bundled resources, and often for initializing a component's state. It may return nothing and instead set up internal state.
- **`read`** means _"consume bytes or records as they are."_ It is lower-level than `load`, and the result is not interpreted. `readFile` gives you contents, while `loadConfig` gives you a usable config object.

```text
getUser()        → from memory/field
fetchUser()      → from API/database
loadUser()       → from disk/storage into the current object or state
readUserFile()   → raw bytes/text, nothing more
```

### Choosing between: `get` vs. `find` vs. `lookup`

- **`get`**: the thing is expected to exist. If it doesn't, that's an error (throw), e.g. `getUserById` throws `NotFound`.
- **`find`**: the thing may legitimately be absent. Return `null`, `undefined`, or `Optional`, e.g. `findUserByEmail` returns `User | null`.
- **`lookup`**: a key-to-value resolution in a known table or registry, e.g. `lookupCountryName(code)`.

> **Tip:** Using `get` for "must exist" and `find` for "might not exist" gives callers a clear signal about whether to handle absence.

### Choosing between: `list` vs. `query` vs. `find`

- **`list`**: return many items, usually with no filtering or only simple paging.
- **`query`**: return many items matching structured criteria.
- **`find`**: return one item (or the first match), or several if named `findAll...`.

---

## 2. Creating / Updating / Deleting

These verbs **change state**, and the main distinction is **what exactly changes** and whether the change is destructive.

### Creating

| Verb           | Definition                                                               | Typical examples                                                |
| -------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------- |
| `create`       | Bring a new entity into existence, usually persisted or registered.      | `createUser(data)`, `createOrder(cart)`, `createTable(schema)`  |
| `add`          | Insert an element into an **existing** collection.                       | `addItem(cart, item)`, `addListener(fn)`, `addRole(user, role)` |
| `insert`       | Place an element at a specific position, or add a row to a database.     | `insertRow(table, row)`, `insertAt(list, index, item)`          |
| `build`        | Assemble a complex object step by step from parts.                       | `buildQuery(filters)`, `buildRequest(opts)`                     |
| `make`         | Informal "construct and return." Common in factory-like helpers.         | `makeError(code)`, `makeId()`                                   |
| `generate`     | Produce something new algorithmically (often random or derived).         | `generateToken()`, `generateReport(data)`, `generateUuid()`     |
| `new` / `init` | Prepare an instance for use. Often used as a constructor-like helper.    | `initCache()`, `newSession()`                                   |
| `register`     | Record something with a system so it can be recognized later.            | `registerUser(info)`, `registerRoute(path, handler)`            |
| `append`       | Add to the **end** of something.                                         | `appendLog(entry)`, `appendToFile(path, text)`                  |
| `prepend`      | Add to the **start** of something.                                       | `prependHeader(text)`                                           |
| `push`         | Add to the end of a stack, queue, or list (or send changes to a remote). | `pushItem(stack, x)`, `pushToRemote()`                          |
| `enqueue`      | Add an item to a queue for later processing.                             | `enqueueJob(job)`                                               |

### Updating

| Verb                      | Definition                                                   | Typical examples                                            |
| ------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------- |
| `update`                  | Modify an existing entity's fields in place (often partial). | `updateUser(id, changes)`, `updateStatus(order, "shipped")` |
| `set`                     | Assign a specific value to a property or setting.            | `setTimeout(ms)`, `setTheme("dark")`                        |
| `replace`                 | Substitute one thing entirely with another.                  | `replaceUser(id, newUser)`, `replaceAll(text, a, b)`        |
| `merge`                   | Combine two sources, reconciling overlaps.                   | `mergeConfigs(a, b)`, `mergeBranches(src, dst)`             |
| `patch`                   | Apply a partial, targeted modification.                      | `patchUser(id, delta)`                                      |
| `upsert`                  | Update if exists, otherwise insert.                          | `upsertCustomer(record)`                                    |
| `save`                    | Persist the current state to storage.                        | `saveDraft(doc)`, `saveSettings()`                          |
| `store`                   | Place data into a storage location.                          | `storeToken(token)`, `storeInCache(key, val)`               |
| `write`                   | Emit raw data to a file, stream, or device.                  | `writeFile(path, data)`, `writeLog(msg)`                    |
| `refresh`                 | Re-obtain current data to replace stale data.                | `refreshToken()`, `refreshView()`                           |
| `sync`                    | Make two sources consistent with each other.                 | `syncCalendars()`, `syncToServer()`                         |
| `increment` / `decrement` | Adjust a numeric value by one step.                          | `incrementCounter()`, `decrementStock(sku)`                 |
| `toggle`                  | Flip between two states.                                     | `toggleSidebar()`, `toggleFlag(name)`                       |
| `reset`                   | Return to the initial or default state.                      | `resetForm()`, `resetPassword(user)`                        |
| `apply`                   | Put a change, rule, or configuration into effect.            | `applyDiscount(cart, code)`, `applyMigration(m)`            |

### Deleting

| Verb                  | Definition                                                                    | Typical examples                               |
| --------------------- | ----------------------------------------------------------------------------- | ---------------------------------------------- |
| `delete`              | Permanently or logically remove an entity from storage.                       | `deleteUser(id)`, `deleteFile(path)`           |
| `remove`              | Take an element out of a collection (the element may still exist elsewhere).  | `removeItem(cart, item)`, `removeListener(fn)` |
| `clear`               | Empty a container while keeping the container itself.                         | `clearCache()`, `clearSelection()`             |
| `drop`                | Discard or destroy, usually for structures (tables, indexes) or ignored data. | `dropTable(name)`, `dropExpired()`             |
| `purge`               | Remove thoroughly and often irreversibly, usually in bulk.                    | `purgeOldLogs(days)`, `purgeCdnCache()`        |
| `evict`               | Remove entries from a cache because of space or policy.                       | `evictLeastRecentlyUsed()`                     |
| `destroy` / `dispose` | Tear down an object and release its resources.                                | `destroySession()`, `disposeConnection()`      |
| `revoke`              | Withdraw a granted privilege or token.                                        | `revokeAccess(user)`, `revokeToken(t)`         |
| `cancel`              | Stop something pending or in progress.                                        | `cancelOrder(id)`, `cancelRequest(req)`        |

### Choosing between: `create` vs. `add` vs. `insert` vs. `build` vs. `generate`

- **`create`**: makes a _new thing_. The thing didn't exist before.
- **`add`**: puts a thing into an _existing container_. It's about membership, not creation.
- **`insert`**: like `add`, but position matters (index in a list) or it's DB terminology (insert a row).
- **`build`**: assemble from multiple parts, usually returning the object without persisting it.
- **`generate`**: produce through computation or randomness (tokens, reports, IDs).

### Choosing between: `update` vs. `set` vs. `replace` vs. `patch` vs. `save`

- **`set`**: assign _one_ value to _one_ property. Trivial, direct.
- **`update`**: modify an entity, usually several fields, with existing data otherwise preserved.
- **`patch`**: apply a partial delta. It stresses that only the listed fields change.
- **`replace`**: overwrite the entire thing. Unlisted fields are lost.
- **`save`**: persist what's in memory to storage. It doesn't describe _what_ changed, only that it's being written.

### Choosing between: `remove` vs. `delete` vs. `clear` vs. `purge`

- **`remove`**: detach from a collection. The object may live on elsewhere.
- **`delete`**: eliminate the entity from its system of record.
- **`clear`**: empty the container, keeping it alive.
- **`purge`**: sweeping, bulk, often irreversible deletion.

### Choosing between: `update` vs. `refresh` vs. `sync`

- **`update`**: change data to _new values you supply_.
- **`refresh`**: re-obtain data from the source because the current copy may be stale.
- **`sync`**: reconcile two sides so they agree, potentially in both directions.

---

## 3. Validating / Checking

These verbs answer questions or enforce rules. The key distinction is **return a boolean** vs. **throw/raise** vs. **return a detailed result**.

| Verb / Prefix       | Definition                                                                          | Typical examples                                                              |
| ------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `is`                | Boolean predicate about **state or identity**.                                      | `isEmpty(list)`, `isAdmin(user)`, `isValidEmail(str)`                         |
| `has`               | Boolean predicate about **possession or presence**.                                 | `hasPermission(user, p)`, `hasItems(cart)`, `hasKey(map, k)`                  |
| `can`               | Boolean predicate about **capability or permission**.                               | `canEdit(user, doc)`, `canRetry(job)`                                         |
| `should`            | Boolean predicate about **a recommendation or policy decision**.                    | `shouldRetry(err)`, `shouldRender(props)`                                     |
| `does` / `contains` | Boolean predicate for inclusion.                                                    | `containsDuplicates(list)`, `doesFileExist(path)`                             |
| `exists`            | Boolean check for existence.                                                        | `exists(path)`, `userExists(id)`                                              |
| `validate`          | Check data against rules; yield a **result** with errors or **throw**.              | `validateForm(values)`, `validateSchema(doc)`                                 |
| `verify`            | Confirm authenticity or correctness (often security-related).                       | `verifySignature(msg, sig)`, `verifyPassword(pw, hash)`, `verifyEmail(token)` |
| `check`             | General-purpose inspection. The result varies by convention.                        | `checkHealth()`, `checkBalance(acct)`                                         |
| `ensure`            | Make sure a condition holds. **Create or fix** if needed, or throw if not possible. | `ensureDirectoryExists(path)`, `ensureLoggedIn()`                             |
| `assert`            | Declare an invariant, throwing or aborting if false.                                | `assertPositive(n)`, `assertNotNull(x)`                                       |
| `require`           | Demand a precondition, throwing if unmet.                                           | `requireAuth(req)`, `requireNonNull(x)`                                       |
| `test`              | Run a pattern or condition and return a boolean.                                    | `testRegex(re, s)`                                                            |
| `match`             | Compare against a pattern or expected value.                                        | `matchesPattern(s, re)`, `matchRoute(url)`                                    |
| `compare`           | Determine ordering or difference between two values.                                | `compareVersions(a, b)`, `compareDates(x, y)`                                 |
| `authenticate`      | Establish _who_ someone is.                                                         | `authenticateUser(credentials)`                                               |
| `authorize`         | Determine _what_ someone may do.                                                    | `authorizeRequest(user, action)`                                              |
| `sanitize`          | Clean untrusted input to make it safe.                                              | `sanitizeHtml(input)`, `sanitizeFilename(name)`                               |

### Choosing between: `is` / `has` / `can` / `should`

| Prefix   | Question it answers                      | Example                 |
| -------- | ---------------------------------------- | ----------------------- |
| `is`     | _What state is it in? What is it?_       | `isActive(user)`        |
| `has`    | _Does it contain or own X?_              | `hasChildren(node)`     |
| `can`    | _Is it allowed or able to?_              | `canDelete(user, file)` |
| `should` | _Is it advisable or required by policy?_ | `shouldCache(response)` |

Booleans read best as natural questions. Avoid vague forms such as `checkUser()` when you return a boolean, and use `isActiveUser()` or `hasAccess()` instead.

### Choosing between: `validate` vs. `verify` vs. `check` vs. `assert` vs. `ensure`

- **`validate`**: _Does this input satisfy the rules?_ (format, schema, constraints). It returns a result object or errors, or throws.
- **`verify`**: _Is this genuine or correct?_ (signatures, tokens, passwords, checksums). It often involves cryptography or trust.
- **`check`**: _Look at it and tell me._ This is vague. If your function returns a boolean, prefer `is`/`has`/`can`. If it reports status, prefer a more specific verb.
- **`assert`**: _This must be true, or the program is wrong._ Use it for invariants and programmer errors.
- **`require`**: _The caller must satisfy this precondition._ Use it for argument and precondition checks.
- **`ensure`**: _Make this true if it isn't already, then continue._ It has a side effect (e.g. create the folder if missing). Don't use it for pure checks.

```text
isValidEmail(s)             → boolean
validateEmail(s)            → { valid, errors } or throws ValidationError
verifyEmail(token)          → confirms ownership of the address
ensureDirectoryExists(p)    → creates it if absent
assertDirectoryExists(p)    → throws if absent, never creates
```

### Choosing between: `authenticate` vs. `authorize` vs. `verify`

- **`authenticate`**: prove identity ("who are you?")
- **`authorize`**: grant or deny access ("what may you do?")
- **`verify`**: validate a specific artifact (token, signature, code) used in the above

---

## 4. Transforming / Formatting

These verbs convert data from one form to another. They should be **pure** (no side effects) unless the name says otherwise.

| Verb                                 | Definition                                                                  | Typical examples                                                 |
| ------------------------------------ | --------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| `parse`                              | Convert **text or raw input into structured data**. Can fail on bad input.  | `parseConfig(text)`, `parseDate(str)`, `parseJson(s)`            |
| `serialize` / `stringify` / `encode` | Convert structured data **into a transportable or storable form**.          | `serializeUser(u)`, `stringifyQuery(obj)`, `encodeBase64(bytes)` |
| `deserialize` / `decode`             | Reverse of serialize or encode.                                             | `deserializeMessage(bytes)`, `decodeJwt(token)`                  |
| `format`                             | Convert a value into a **human-readable or specific textual presentation**. | `formatCurrency(n)`, `formatDate(d, "YYYY-MM-DD")`               |
| `render`                             | Produce visual or markup output from data or a template.                    | `renderTemplate(tpl, data)`, `renderChart(data)`                 |
| `convert`                            | Change something from one type or unit to another.                          | `convertCelsiusToFahrenheit(c)`, `convertToPdf(doc)`             |
| `to`                                 | Concise conversion prefix, returning a new representation (`toX`).          | `toString()`, `toArray(iter)`, `toSnakeCase(s)`                  |
| `from`                               | Construct from another representation (`fromX`).                            | `fromJson(s)`, `fromTimestamp(ms)`                               |
| `map`                                | Apply a function to every element, producing a new collection.              | `mapUsersToIds(users)`                                           |
| `transform`                          | General-purpose reshaping. Prefer something more specific when you can.     | `transformResponse(raw)`                                         |
| `normalize`                          | Bring data to a standard, canonical form.                                   | `normalizeEmail(s)`, `normalizeWhitespace(t)`                    |
| `sanitize`                           | Strip or escape dangerous content.                                          | `sanitizeInput(s)`                                               |
| `escape` / `unescape`                | Add or remove escape sequences.                                             | `escapeHtml(s)`, `unescapeUrl(s)`                                |
| `trim` / `truncate` / `pad`          | Adjust length or whitespace.                                                | `trimWhitespace(s)`, `truncate(text, 80)`, `padLeft(s, 5)`       |
| `split` / `join`                     | Divide into parts, or combine parts.                                        | `splitLines(text)`, `joinPath(a, b)`                             |
| `flatten`                            | Collapse nested structure into a flat one.                                  | `flattenObject(o)`, `flattenArray(a)`                            |
| `group`                              | Organize items into categories.                                             | `groupByStatus(orders)`                                          |
| `sort` / `order`                     | Arrange by a criterion.                                                     | `sortByDate(items)`                                              |
| `reduce` / `aggregate`               | Combine many values into one summary.                                       | `reduceToTotal(items)`, `aggregateByMonth(rows)`                 |
| `compress` / `decompress`            | Reduce or restore data size.                                                | `compressImage(img)`, `decompressGzip(buf)`                      |
| `encrypt` / `decrypt` / `hash`       | Cryptographic transformations.                                              | `encryptPayload(p)`, `hashPassword(pw)`                          |
| `clone` / `copy`                     | Duplicate a value.                                                          | `cloneDeep(obj)`, `copyFile(src, dst)`                           |
| `wrap` / `unwrap`                    | Enclose in, or extract from, a container or envelope.                       | `wrapError(err)`, `unwrapResult(res)`                            |

### Choosing between: `parse` vs. `deserialize` vs. `decode`

- **`parse`**: _interpret text according to a grammar._ It's usually forgiving of formats and strict about syntax (`parseDate`, `parseUrl`).
- **`deserialize`**: _rebuild an object from a stored or wire format_ (JSON, protobuf, binary), typically the exact inverse of `serialize`.
- **`decode`**: _reverse an encoding_ (Base64, UTF-8, JWT). It maps representation to representation, with no domain object necessarily rebuilt.

### Choosing between: `format` vs. `render` vs. `stringify` vs. `toString`

- **`format`**: apply presentation rules (locale, patterns). The result is for people.
- **`stringify` / `serialize`**: produce a machine-readable string for transport or storage.
- **`toString`**: a default textual representation of an object (usually for debugging).
- **`render`**: produce richer output (markup, UI, images) from data and a template.

### Choosing between: `convert` vs. `to` vs. `transform` vs. `map`

- **`toX`**: the shortest, clearest option for a simple type change (`toNumber`).
- **`convertXToY`**: use when the conversion needs both ends named, such as units or formats.
- **`map`**: apply to _each element_ of a collection.
- **`transform`**: a vague catch-all. Choose a more specific verb if one fits.

### Choosing between: `normalize` vs. `sanitize` vs. `escape`

- **`normalize`**: canonicalize equivalent values (lowercase email, trimmed whitespace).
- **`sanitize`**: remove or neutralize harmful content (strip `<script>`).
- **`escape`**: preserve all content but encode special characters for a target context (HTML, SQL, URL).

---

## 5. Computing / Calculating

| Verb                              | Definition                                                                            | Typical examples                                                     |
| --------------------------------- | ------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `calculate`                       | Determine a value by applying **arithmetic or a known formula** to inputs.            | `calculateTax(amount, rate)`, `calculateAverage(nums)`               |
| `compute`                         | Derive a result through **a process or algorithm**, which may be heavy or multi-step. | `computeHash(data)`, `computeLayout(tree)`, `computeShortestPath(g)` |
| `evaluate`                        | Determine the value of an expression, rule, or condition.                             | `evaluateExpression(ast)`, `evaluateRule(rule, ctx)`                 |
| `estimate`                        | Produce an approximate result.                                                        | `estimateDeliveryDate(order)`                                        |
| `derive`                          | Obtain a value logically from other values.                                           | `deriveKeyFromPassword(pw)`, `deriveTotals(items)`                   |
| `count`                           | Return how many.                                                                      | `countActiveUsers()`                                                 |
| `sum` / `average` / `min` / `max` | Standard aggregates.                                                                  | `sumLineItems(items)`, `maxScore(results)`                           |
| `measure`                         | Observe and quantify a real-world or runtime property.                                | `measureLatency(fn)`, `measureText(str)`                             |
| `predict` / `infer`               | Produce model-based outputs.                                                          | `predictChurn(user)`, `inferType(expr)`                              |
| `resolve`                         | Determine the final value after considering rules or dependencies.                    | `resolveConflict(a, b)`                                              |

### Choosing between: `compute` vs. `calculate`

These overlap heavily, and many codebases use them interchangeably. If you want a useful distinction:

- **`calculate`**: formula-driven, usually numeric, and conceptually simple ("apply the formula"). It reads like business logic: `calculateShipping`, `calculateInterest`.
- **`compute`**: algorithmic or potentially expensive; the _process_ matters. It suggests CPU work, caching, or memoization: `computeChecksum`, `computeDiff`, `computeLayout`.

**Rule of thumb:** `calculate` for business or math formulas; `compute` for algorithmic or heavier derivations. Either way, be consistent within a codebase.

### Choosing between: `evaluate` vs. `compute` vs. `derive`

- **`evaluate`**: _interpret_ something (expression, policy, rule) and produce its result.
- **`compute`**: run a procedure to get a value.
- **`derive`**: get a value logically implied by other data, often without extra input.

---

## 6. Searching / Filtering / Selecting

| Verb                            | Definition                                                                     | Typical examples                                   |
| ------------------------------- | ------------------------------------------------------------------------------ | -------------------------------------------------- |
| `search`                        | Look through a body of data for items relevant to a query, often with ranking. | `searchProducts(text)`, `searchDocuments(q)`       |
| `find`                          | Locate a specific item (see [section 1](#1-retrieving--fetching)).             | `findById(id)`, `findFirst(items, pred)`           |
| `filter`                        | **Keep** only the elements that satisfy a predicate.                           | `filterActiveUsers(users)`                         |
| `exclude` / `reject`            | **Drop** elements that satisfy a predicate.                                    | `excludeDeleted(items)`                            |
| `select`                        | Choose one or more items or fields (picking from options).                     | `selectColumns(cols)`, `selectItem(id)`            |
| `pick` / `omit`                 | Choose or exclude specific keys of an object.                                  | `pickFields(obj, ["id"])`, `omitSensitive(obj)`    |
| `scan`                          | Walk through data looking for patterns or conditions.                          | `scanForSecrets(repo)`, `scanPorts(host)`          |
| `match`                         | Test or locate pattern matches.                                                | `matchAll(re, text)`                               |
| `locate`                        | Determine the position or location of something.                               | `locateElement(selector)`                          |
| `detect`                        | Notice or identify a condition, feature, or change.                            | `detectLanguage(text)`, `detectChanges(a, b)`      |
| `discover`                      | Identify what's available dynamically.                                         | `discoverServices()`                               |
| `iterate` / `traverse` / `walk` | Visit elements in sequence or structure.                                       | `traverseTree(root, visit)`, `walkDirectory(path)` |

### Choosing between: `search` vs. `find` vs. `filter` vs. `query`

- **`search`**: relevance-oriented, fuzzy, text-like; it may return ranked results.
- **`find`**: exact or predicate-based lookup of a specific item.
- **`filter`**: narrow an _existing_ collection using a condition. It doesn't go out and get anything.
- **`query`**: a structured request to a data store.

### Choosing between: `filter` vs. `select` vs. `pick`

- **`filter`**: reduces _which items_ are in a collection.
- **`select`**: chooses _from available options_ (UI or SQL column selection).
- **`pick`**: chooses _which properties_ of an object are kept.

---

## 7. Handling Side Effects / Events

These verbs relate to **reacting to things that happen**, or **causing effects outside the function** (I/O, notifications, state changes elsewhere). Names should make side effects obvious to the reader.

### Responding to events

| Verb                        | Definition                                                          | Typical examples                                               |
| --------------------------- | ------------------------------------------------------------------- | -------------------------------------------------------------- |
| `handle`                    | The function **is the response** to an event, request, or error.    | `handleClick(e)`, `handleRequest(req)`, `handleError(err)`     |
| `on`                        | Registration or handler-name prefix for events (`onX`).             | `onSubmit`, `onUserCreated`, `onConnectionLost`                |
| `process`                   | Perform the full set of operations needed on an input or work item. | `processPayment(order)`, `processQueue()`, `processImage(img)` |
| `dispatch`                  | Send an action or event to the appropriate handler.                 | `dispatchAction(a)`, `dispatchEvent(evt)`                      |
| `route`                     | Direct input to the proper destination.                             | `routeRequest(req)`                                            |
| `subscribe` / `unsubscribe` | Start or stop receiving a stream of events.                         | `subscribeToUpdates(cb)`, `unsubscribe(topic)`                 |
| `listen`                    | Wait for and respond to incoming events or connections.             | `listenOnPort(8080)`                                           |
| `observe` / `watch`         | Monitor something for changes and react.                            | `watchFile(path, cb)`, `observeResize(el)`                     |
| `intercept`                 | Step into the flow and optionally modify it.                        | `interceptRequest(fn)`                                         |
| `consume`                   | Take messages or items from a stream or queue and act on them.      | `consumeMessages(queue)`                                       |
| `receive`                   | Accept incoming data or messages.                                   | `receiveWebhook(req)`                                          |

### Causing effects

| Verb                    | Definition                                                                            | Typical examples                                     |
| ----------------------- | ------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| `emit` / `publish`      | Broadcast an event or message to listeners.                                           | `emitChange(state)`, `publishEvent(topic, msg)`      |
| `trigger` / `fire`      | Cause an event or process to start.                                                   | `triggerRebuild()`, `fireEvent("saved")`             |
| `notify`                | Inform interested parties (user or observers).                                        | `notifySubscribers(msg)`, `notifyUser(id, text)`     |
| `send`                  | Transmit data to a recipient or remote system.                                        | `sendEmail(to, body)`, `sendRequest(req)`            |
| `post` / `submit`       | Deliver data for processing.                                                          | `submitForm(data)`, `postComment(c)`                 |
| `log`                   | Record diagnostic information.                                                        | `logError(err)`, `logRequest(req)`                   |
| `track` / `record`      | Capture usage or analytics information.                                               | `trackEvent(name)`, `recordMetric(name, v)`          |
| `invoke` / `call`       | Execute a function or remote procedure.                                               | `invokeLambda(name)`, `callWebhook(url)`             |
| `execute` / `run`       | Carry out a command, task, or program.                                                | `executeQuery(sql)`, `runMigrations()`, `runJob(id)` |
| `schedule`              | Arrange for something to run later.                                                   | `scheduleJob(fn, time)`                              |
| `retry`                 | Attempt an operation again after failure.                                             | `retryRequest(req, 3)`                               |
| `throttle` / `debounce` | Limit how often something can run.                                                    | `throttleRequests(fn)`, `debounceSearch(fn)`         |
| `flush`                 | Force buffered data to be written or sent.                                            | `flushLogs()`, `flushCache()`                        |
| `sync`                  | Reconcile with an external system (see [section 2](#2-creating--updating--deleting)). | `syncState()`                                        |
| `redirect`              | Send the user or request elsewhere.                                                   | `redirectToLogin()`                                  |
| `navigate`              | Move to another view or route.                                                        | `navigateToProfile(id)`                              |

### Choosing between: `handle` vs. `on` vs. `process`

- **`handleX`**: the function that _implements_ the response ("this is the handler"). The name is usually internal to a component.
- **`onX`**: the _hook or callback slot_ where a handler gets attached (`onClick={handleClick}`).
- **`process`**: a general multi-step operation on an input (heavier than `handle`, and not necessarily event-driven).

```js
<button onClick={handleSave} /> // onClick = slot, handleSave = implementation
```

### Choosing between: `emit` vs. `publish` vs. `trigger` vs. `dispatch` vs. `notify`

- **`emit`**: raise an event from within an emitter object (Node-style event emitters).
- **`publish`**: broadcast to a topic or channel, with decoupled subscribers (pub/sub systems).
- **`trigger`**: _cause_ something to start, such as a handler, build, or workflow.
- **`dispatch`**: _deliver_ an action or event to its handlers (Redux, DOM `dispatchEvent`).
- **`notify`**: _tell_ a party about a change, with a user-facing or observer-pattern flavor.

### Choosing between: `run` vs. `execute` vs. `invoke` vs. `call`

- **`run`**: start a process, job, or task (`runTests`).
- **`execute`**: carry out a defined command or statement (`executeQuery`).
- **`invoke` / `call`**: trigger a specific function or remote endpoint (`invokeCallback`, `callApi`).

### Choosing between: `log` vs. `track` vs. `record`

- **`log`**: diagnostic or operational messages for developers.
- **`track`**: product or behavioral analytics ("user did X").
- **`record`**: persist or capture a data point or session (metrics, audio, history).

### Choosing between: `throttle` vs. `debounce`

- **`throttle`**: allow at most one execution per time interval, so it runs regularly during a burst.
- **`debounce`**: wait until calls stop for a period, then run once, so it runs after a burst.

---

## 8. Lifecycle / Resource Management

| Verb                              | Definition                                                                                      | Typical examples                                               |
| --------------------------------- | ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| `initialize` / `init`             | Set up initial state, once, before use.                                                         | `initializeApp()`, `initLogger()`                              |
| `setup`                           | Prepare an environment or component for operation (noun form is `setup`, verb form is `setUp`). | `setUpTestDatabase()`                                          |
| `configure`                       | Apply settings to behavior.                                                                     | `configureLogger(opts)`, `configureRoutes(app)`                |
| `bootstrap`                       | Perform the entire startup sequence.                                                            | `bootstrapApplication()`                                       |
| `start` / `stop`                  | Begin or end a long-running activity.                                                           | `startServer()`, `stopPolling()`                               |
| `open` / `close`                  | Acquire or release access to a resource.                                                        | `openConnection()`, `closeFile(f)`                             |
| `connect` / `disconnect`          | Establish or end a link to another system.                                                      | `connectToDatabase()`, `disconnect()`                          |
| `acquire` / `release`             | Take or give back a lock or pooled resource.                                                    | `acquireLock(key)`, `releaseConnection(c)`                     |
| `attach` / `detach`               | Associate or dissociate one thing with another.                                                 | `attachListener(el, fn)`, `detachVolume(id)`                   |
| `mount` / `unmount`               | Make something available in a hierarchy (UI or filesystem).                                     | `mountComponent(c)`, `unmountDrive()`                          |
| `enable` / `disable`              | Turn a feature or behavior on or off.                                                           | `enableLogging()`, `disableCache()`                            |
| `pause` / `resume`                | Temporarily halt, then continue.                                                                | `pauseUpload()`, `resumeDownload()`                            |
| `restart`                         | Stop and start again.                                                                           | `restartService()`                                             |
| `shutdown` / `terminate`          | End a process or system cleanly or forcibly.                                                    | `shutdownGracefully()`, `terminateWorker(id)`                  |
| `cleanup`                         | Release resources and undo temporary state (noun `cleanup`, verb `cleanUp`).                    | `cleanUpTempFiles()`                                           |
| `deploy` / `migrate` / `rollback` | Release, upgrade, or revert versions or schemas.                                                | `deployRelease(v)`, `migrateSchema()`, `rollbackTransaction()` |
| `warm` / `preload` / `prefetch`   | Do work early so later use is faster.                                                           | `warmCache()`, `preloadAssets()`, `prefetchNextPage()`         |

### Choosing between: `init` vs. `setup` vs. `configure` vs. `bootstrap`

- **`init`**: put an object or module into a usable initial state.
- **`setup`**: prepare surrounding conditions (test fixtures, environments).
- **`configure`**: apply _settings_. The behavior is customized, not constructed.
- **`bootstrap`**: orchestrate the _whole startup chain_ of an application.

### Choosing between: `start` vs. `run` vs. `open` vs. `connect`

- **`start`**: begin an ongoing activity or service.
- **`run`**: execute something to completion.
- **`open`**: gain access to a resource (file, stream).
- **`connect`**: establish a link to a remote party.

### Choosing between: `cleanup` vs. `dispose` vs. `close` vs. `destroy`

- **`close`**: end access to a resource you opened.
- **`dispose`**: release the resources an object holds (often paired with `using` or `try/finally` patterns).
- **`destroy`**: tear the object down entirely (usually irreversible).
- **`cleanup`**: undo the temporary leftovers of an operation.

---

## 9. Quick Decision Cheatsheet

| If your function…                             | Reach for…                           |
| --------------------------------------------- | ------------------------------------ |
| returns a field or in-memory value            | `get`                                |
| calls an API or database                      | `fetch`                              |
| reads local data into memory or state         | `load`                               |
| might not find the thing                      | `find` (return nullable)             |
| must find the thing or fail                   | `get` (throw if missing)             |
| returns a boolean about state                 | `is…`                                |
| returns a boolean about ownership or presence | `has…`                               |
| returns a boolean about permission or ability | `can…`                               |
| checks rules and returns or throws errors     | `validate`                           |
| confirms authenticity (signature, token)      | `verify`                             |
| creates a missing precondition if absent      | `ensure`                             |
| crashes on a violated invariant               | `assert` / `require`                 |
| turns text into structured data               | `parse`                              |
| turns structured data into text or bytes      | `serialize` / `stringify` / `encode` |
| prepares data for human display               | `format`                             |
| produces markup, UI, or images                | `render`                             |
| changes type or unit                          | `to…` / `convert`                    |
| applies a formula                             | `calculate`                          |
| runs an algorithm or heavy derivation         | `compute`                            |
| keeps only matching items                     | `filter`                             |
| puts a thing into an existing collection      | `add`                                |
| brings a brand-new entity into existence      | `create`                             |
| changes some fields                           | `update` / `patch`                   |
| overwrites completely                         | `replace` / `set`                    |
| removes from storage                          | `delete`                             |
| detaches from a collection                    | `remove`                             |
| is the event response                         | `handle…`                            |
| announces something happened                  | `emit` / `publish` / `notify`        |
| starts or stops a long-running thing          | `start` / `stop`                     |
| releases resources                            | `close` / `dispose`                  |

---

## 10. General Naming Principles

1. **Match the verb to the promise.** A function named `get…` that makes a network call, or `is…` that mutates state, misleads readers. The verb sets expectations about cost, failure modes, and side effects.
2. **Be as specific as honestly possible.** Prefer `fetchInvoicesForCustomer` over `processInvoices` or `handleData`. Vague verbs (`do`, `handle`, `process`, `manage`, `run`) are a last resort.
3. **Be consistent within a codebase.** If your team uses `fetch` for remote reads, don't sneak in `retrieve` or `pull` for the same thing. A project glossary pays for itself.
4. **Make side effects visible.** Pure functions can have neutral names (`formatDate`). Functions that write, send, or mutate should say so (`saveUser`, `sendEmail`, `clearCache`).
5. **Signal sync vs. async and failure style where it matters.** Some teams add suffixes (`…Async`, `…OrThrow`, `try…` that returns a result or `false`). Pick a convention and keep to it.
6. **Booleans read as questions.** Use `is`, `has`, `can`, `should` and positive phrasing (`isEnabled`, not `isNotDisabled`).
7. **Pair verbs symmetrically.** `open/close`, `start/stop`, `add/remove`, `acquire/release`, `subscribe/unsubscribe`, `serialize/deserialize`, `encode/decode`. If one half of the pair exists, its counterpart should be the obvious opposite.
8. **Mind casing conventions.** `camelCase` (JS, Java), `snake_case` (Python, Rust, Ruby), `PascalCase` (C#, Go exported). The verb choice is the same across them.
9. **Avoid redundant context.** In `UserService`, prefer `fetchById` over `fetchUserById` unless the extra context removes ambiguity.
10. **Prefer plain words over clever ones.** `remove` beats `yeet`, and `calculate` beats `crunch`. Clarity outlasts novelty.
