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
        - ~~`string` as key: Very simple, but can get very long.~~
        - ~~`hash(string)` as key: Fixed length keys, but hashing has an overhead.~~

### 2. Reverse Proxy
- Remove hop headers, from both **Requests** and **Responses**-
    - `Connection`
    - `Proxy-Connection`
    - `Keep-Alive`
    - `Proxy-Authenticate`
    - `Proxy-Authorization`
    - `Te`
    - `Trailer`
    - `Transfer-Encoding`
    - `Upgrade`
    > List source: https://go.dev/src/net/http/httputil/reverseproxy.go

- Transform the client URL to backend server's URLs
- Consider passing of actual IPs through `X-Forwarded-For` header
