# Goomerang - HTTP Proxy

## Fundamentals
- HTTP reverse proxy
- Supports request caching (in-memory cache)
- Cannot use `net/http/httputil.ReverseProxy`
- Other cool and useful features

## Components
### 1. Cache
- Store response for a request, and use for future requests.
- Max Cache size (Number of items? or Memory?): Memory
- TTL (After how much time to delete unused items?): X minutes
- Caching Headers:
    - Send `X-Cache-Status` in response, with basic values
        - **HIT**: Response sent from cache
        - **MISS**: Response from upstream, not from cache
        - **BYPASS**: Cache intentionally skipped because of rules

- **Caching Strategy**:
    - Cache only for `GET` and `HEAD` requests (2xx responses only).
    - Invalidate cache:
        - For keys if received 2xx response for Unsafe methods: `POST/PUT/DELETE/PATCH`
        - After TTL expires for keys
    - Do **NOT** cache response:
        - Do NOT honour `Cache-Control` header in **request** _(just like traefik/nginx/haproxy)_
        - If **Response** header:
            - `Cache-Control: private`, `no-cache`, or `no-store`
            - `Set-Cookie` header is present
        - Or if **request** contained an `Authorization` header
        - EXCEPTIONS:
            - If **Response** headers:
                - `Cache-Control: public`, `s-maxage`, or `must-revalidate`

- **Cache Key**:
    - As per **RFC 7234**, use:
        - **"request method"** + **"complete URL"**
        - Normalise (lower case, etc.) to avoid duplicates
        - Sort the query parameters to avoid duplicates
        - **Edge case:** Consider using these headers in the key if they're present:
            - `Accept-Encoding`: Prevents serving gzip to plain and vice-versa
            - `Accept-Language`: Prevents serving english to french and vice-versa
    - For key have multiple options:
        - `struct` as key, maybe like this:
            ```go
            type CacheKey struct {
                Method string
                URI string
                Encoding string
                Language string
            }
            ```
            - Pros: Readable, Maintainable, Very fast, zero-collisions (internal hashing by Go).
            - Cons: Tightly coupled with custom cache _(can be solved with generics)_, cannot support external cache in future _(can add String() method to flatify the struct as a string)_.
            > **FEATURE IDEA**: Can create an interface abstraction to plug custom/external caches: e.g. Redis, etc.
        - ~~`string` as key: Very simple, but can get very long.~~
        - ~~`hash(string)` as key: Fixed length keys, but hashing has an overhead.~~

- **Cache Implementation**:
    - In the Cache need to store-
        - **Global TTL**: Can be overriden by entry level TTL
        - **Max Cache Size (in bytes)**
        - **Used Cache Size (in bytes)**: For accurate size calculation, will have to use `len` computation on every item of the cache struct.
            > **FEATURE IDEA**: Can expose cache metrics (max, used, remaining) as a feature.
    - Most reverse proxies _(traefik, nginx, haproxy, kong, envoy)_
rely on a combination of **LRU + TTL** for cache eviction.
    - Can use built-in Go `map` for fast lookups, `struct` keys will map to linked-list element pointer, like this-
        ```json
        {
            "ABC": "0x123",
            "PQR": "0x673",
            "XYZ": "0x736"
        }
        ```
    - And the linked-list will store the actual payload to cache, it will keep the **"most recently used"** elements towards the **head**, and **"least recently used"** elements towards the **tail**, like this-
        ```
        {Response.Body, TTL, AccessedAt} <=> {...} <=> {...}
        0x123                                0x673     0x736
        ```
        > Can use stdlib's https://pkg.go.dev/container/list for doubly-linked list.
        
        > **FEATURE IDEA**: Option to swap with other Linked List implementation.
    - Storing the `TTL`, and `AccessedAt` allows to set custom TTL on individual items.
        - **Passive Eviction:**
            - **TTL**: Can do `if (AccessedAt + TTL) >= time.Now() then remove`, while **reading** from cache.
            - **Max Cache Size**: Can do `if (UsedCacheSize + NewData) >= MaxCacheSize then keep removing from tail till enough size`, while **reading** from cache.
        - **Active Eviction:** Can run an async job in the background every X minutes to go through all the cached items, and remove like this: `if (AccessedAt + TTL) >= time.Now() then remove`

### 2. Reverse Proxy

#### Implementation
1. Clone the request `r.Clone()`
2. Check if response can be served from cache, if yes then serve it and return
3. Remove hop headers from request
    - Parse the incoming `Connection` header value and remove any header keys listed
    - List of hop-headers:
        - `Connection`
        - `Proxy-Connection`
        - `Keep-Alive`
        - `Proxy-Authenticate`
        - `Proxy-Authorization`
        - `Te`
        - `Trailer`
        - `Transfer-Encoding`
        - `Upgrade`
4. Create final upstream server URL by joining request and upstream URL, handle edge cases, example-
    - Multiple slashes:
        ```
        Request: "http://localhost:8080/status/200/"
        Upstream: "http://httpbin.org/"
        Incorrect: "http://httpbin.org//status/200/"
        Correct: "http://httpbin.org/status/200/"
        ```
    - Joining query params (must be sorted for the cache key to be consistent):
        ```
        Request: "http://localhost:8080/status/200?key=abc&id=123"
        Upstream: "http://httpbin.org?apikey=xyz"
        Incorrect: "http://httpbin.org//status/200?key=abc&id=123&apikey=xyz"
        Correct: "http://httpbin.org//status/200?apikey=xyz&id=123&key=abc"
        ```
5. Update the `r.URL` with the final upstream URL, and update `Host` header to match the backend
6. Empty the `r.RequestURI`
7. Add the `X-Forwarded-For` header
8. ~~Use `net/http.Client` and call `client.Do(r)`~~, use `transport.RoundTrip`
9. Remove hop headers from response
10. Copy all the response headers
11. Write status code that was received in response
12. ~~`io.Copy` the received response body~~, since body needs to be cached too, can't use `io.Copy`, will have to use `io.ReadAll`
    > **IMPORTANT**: Using `io.ReadAll` is dangerous, reading huge response payloads in memory can crash the proxy, will have to add size limit in future.

    > **IMPORTANT**: Since `response.Header` is a `map`, and `response.Body` is a `slice`, passing and using them around can cause data corruption, so it's safe to do a deep copy, and store it in cache.
13. Check if we can cache the response, if yes then cache it.
14. Return
