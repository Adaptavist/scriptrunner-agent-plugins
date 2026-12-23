# Advance notice: Unirest library upgrade

- Platform: cloud
- Space: SR4JC
- Hierarchy: Release Notes > Breaking Changes
- Doc ID: doc-sr4jc-c74314b5-a287-4c2f-aad8-84db006bd0ab-d14794719fccdbbd
- Source: https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en

## Upgrade overview

ScriptRunner currently uses a Unirest version based on the 2.2.10 release from 2018, which is no longer maintained. Kong Unirest is the actively maintained version today. Upgrading to it gives you:

-   Security: when a vulnerability is found in Kong Unirest, a fix is released and we can apply it. The old version no longer receives fixes.
    
-   Fewer outdated libraries: the old version sends requests through Apache HttpClient 4.5 and Apache HttpAsyncClient 4.1. HttpClient 4.5 now only receives fixes for security issues and major defects, and HttpAsyncClient 4.1 is no longer supported (see the [Apache project status](https://hc.apache.org/status.html)). The new version uses the HTTP client that is built into Java, so it is updated whenever Java is updated.
    
-   Reliability:because this version is maintained, we can apply bug fixes and keep supporting new Java versions.
    

Note: This upgrade is planned to take place in early 2027.

## What stays the same

-   Your existing Unirest code. Calls such as `get`, `post`, `put`, `delete`, `asString`, `asJson` and `asObject` work as they do today, and you don't need to change any imports.
    
-   Scripts that use Apache HttpClient directly, without passing it to Unirest. The Apache classes are still available to import.
    

## What you need to do

1.  Go to ScriptRunner > Deprecation Reports.
2.  Select the Unirest Upgrade tab.
3.  Review the listed scripts that could be affected and the reasons.
4.  Compare those scripts with the examples in [Move from Apache HttpClient to Java HttpClient](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__move-to-java-httpclient).
5.  Update any scripts that require changes.
6.  Apply the fixes we've outlined in the following sections. They work both before and after the upgrade, so you can make them now.

Note: The [deprecation report](../deprecation-notices-overview/deprecation-reports.md) will soon flag any scripts that need updates, so you can focus only on those that require changes. We'll share more details in an upcoming announcement.

## Move from Apache HttpClient to Java HttpClient

Unirest doesn't send requests itself. It passes them to an HTTP client. Until now that was Apache HttpClient. Kong Unirest 4 only works with Java's own HTTP client, `java.net.http.HttpClient`, so your requests will go through that instead.

We've kept the old behaviour wherever we could. The differences below come from Java's client itself, and we can't hide them.

In the examples, Before is how ScriptRunner works today and After is how it will work after the upgrade.

| Change | Check your script if |
| --- | --- |
| [Status text](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__status-text) | It reads `statusText` |
| [Response header names](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__response-header-names) | It loops over response headers or compares their names |
| [Changing a response header](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__changing-a-response-header) | It removes or replaces response headers |
| [Request header names](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__request-header-names) | It sets `Content-Length`, or a header name with spaces or symbols |
| [Accented characters in a header value](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__accented-characters-in-a-header-value) | It sends characters such as `ë` in a header |
| [Cookies](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__cookies) | It sets a `Cookie` header |
| [Using your own Apache client](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__using-your-own-apache-client) | It calls `setHttpClient` or `setAsyncHttpClient` |
| [Async GET requests](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__async-get-requests) | It makes async GET or HEAD requests |
| [Async timeout messages](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__async-timeout-messages) | It reads the error message when an async request times out |
| [Async calls in parallel](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__async-calls-in-parallel) | It runs several async requests at once and depends on exactly when they time out |
| [Superclass of the response headers](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__superclass-of-the-response-headers) | It checks the superclass of the headers object |
| [Retries and the Retry-After header](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__retries-and-the-retry-after-header) | It sends requests that must not be sent twice |
| [Content-Length on GET requests](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__content-length-on-get-requests) | It calls a server or firewall with strict rules about headers |
| [100 Continue responses](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__continue-responses) | It sets an `Expect` header, or the server sends `100 Continue` |
| [Old-style cookies](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__old-style-cookies) | The server sends cookies in a `set-cookie2` header |
| [Invalid response headers](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__invalid-response-headers) | It relies on an error when the server sends a broken header |
| [Responses cut off part-way](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#advance-notice-unirest-library-upgrade--en__responses-cut-off-part-way) | It reads the error message when a connection drops |

## Changes that depend on your script

The Unirest Upgrade tab shows which of your scripts use each of these features.

## Status text

`statusText` will no longer contain the exact text returned by the server. Instead, it will contain the standard text for the status code, or be empty if that code has no standard text.

```
def response = Unirest.get("https://partner.example.com/api").asString()
// The server answers "200 Partner OK"
response.statusText   // Before: "Partner OK"
                      // After:  "OK"
// The server answers "299 Custom Success"
response.statusText   // Before: "Custom Success"
                      // After:  ""
```

What to do: check `response.status`, which is the number, instead of the text.

## Response header names

The capitalisation of a response header name may differ from what the server sent. Each part of the name will start with a capital letter and the rest will be lowercase, so `X-RateLimit-Remaining` becomes `X-Ratelimit-Remaining` and `ETag` becomes `Etag`.

```
// The server sends "X-RateLimit-Remaining: 42"
def headers = Unirest.get("https://partner.example.com/api").asString().headers
// Getting a header by its name still works
headers.getFirst("X-RateLimit-Remaining")   // Before: "42"
                                            // After:  "42"
// Comparing names yourself can stop working
headers.find { it.key == "X-RateLimit-Remaining" }?.value   // Before: ["42"]
                                                            // After:  null
```

If a server sends the same header name with different capitalisation, those headers will be merged into a single header that has multiple values.

```
// The server sends "X-Partner-ID: first" and "x-partner-id: second"
headers.getFirst("x-partner-id")   // Before: "second"
                                   // After:  "first"
headers.get("x-partner-id")        // Before: ["second"]
                                   // After:  ["first", "second"]
```

What to do: get headers with `getFirst`, or ignore capital letters when you compare names.

```
headers.find { it.key.equalsIgnoreCase("X-RateLimit-Remaining") }?.value   // ["42"] before and after
```

## Changing a response header

Some ways of removing or replacing a response header can fail if the header name uses different capital letters. This matters when your script removes a header and then forwards the rest to another system, because the header might still be included.

```
// The server sends "X-RateLimit-Remaining: 42"
headers.keySet().remove("X-RateLimit-Remaining")    // Before: the header is removed
                                                    // After:  the header stays
headers.replace("X-RateLimit-Remaining", ["0"])     // Before: the value is replaced
                                                    // After:  the value stays "42"
```

What to do: use `remove` and `put` on the headers themselves.

```
headers.remove("X-RateLimit-Remaining")
headers.put("X-RateLimit-Remaining", ["0"])
```

## Request header names

A header name that isn't valid in HTTP will throw an exception before the request is sent. This includes names with spaces or characters such as `@`, `(`, `)`, and `/`. Manually setting `Content-Length` will also throw an exception.

```
Unirest.get("https://partner.example.com/api").header("X Custom", "value").asString()
// Before: the request is sent
// After:  UnirestException: invalid header name: "X Custom"
Unirest.get("https://partner.example.com/api").header("Content-Length", "0").asString()
// Before: the request is sent
// After:  UnirestException: restricted header name: "Content-Length"
```

What to do: use only letters, numbers, hyphens and underscores in header names, for example `X-Custom`. Remove any line that sets `Content-Length`, because it is added for you.

## Accented characters in a header value

Characters such as `ë`, `é` and `ü` will be sent as `?`.

```
Unirest.get("https://partner.example.com/api").header("X-Name", "Zoë").asString()
// The server receives
//   Before: "X-Name: Zoë"
//   After:  "X-Name: Zo?"
```

What to do: remove the accents, or encode the value if the server can decode it.

```
Unirest.get("https://partner.example.com/api")
    .header("X-Name", URLEncoder.encode("Zoë", "UTF-8"))   // sends "Zo%C3%AB"
    .asString()
```

## Cookies

If your script sets a `Cookie` header and the server has already set its own cookie, both cookies will be combined into a single `Cookie` header instead of being sent as two separate headers.

```
// An earlier response from this server set the cookie "session=stored"
Unirest.get("https://partner.example.com/api").header("Cookie", "theme=dark").asString()
// The server receives
//   Before: "Cookie: theme=dark" and "Cookie: session=stored"
//   After:  "Cookie: theme=dark; session=stored"
```

What to do:usually nothing, because a single header is the standard format. If the server has a custom way of reading cookies, check that it accepts this format.

## Using your own Apache client

You will no longer be able to give Unirest your own Apache client.

```
import org.apache.http.impl.client.HttpClients
Unirest.setHttpClient(HttpClients.custom().build())
// Before: later requests go through this client
// After:  UnsupportedOperationException: setHttpClient is not supported
```

This also affects:

-   `Unirest.setAsyncHttpClient`, which will throw the same exception.
-   `Options.setOption(Option.HTTPCLIENT, client)`, which won't throw an exception, but your client won't be used.
-   `ClientFactory.getHttpClient()`, which will return `null`.
-   Interceptors added with `Options.addInterceptor`. They can still add headers, but they can't change the URL or read the request body.

What to do: use the Unirest settings for timeouts, redirects and proxies.

```
import io.github.openunirest.http.options.Options
import org.apache.http.HttpHost
Unirest.setTimeouts(5000, 30000)                            // time to connect, and time to wait for data, in milliseconds
Options.followRedirects(false)                              // don't follow redirects
Unirest.setProxy(new HttpHost("proxy.example.com", 8080))   // send requests through a proxy
```

If you need something else, such as your own TLS certificates, call the server with Java's `java.net.http.HttpClient` directly instead of Unirest.

## Async GET requests

If the server closes the connection without answering an async `GET` or `HEAD` request, Unirest will send the request a second time. Your script still receives the same exception as before.

```
// The server closes the connection without answering
Unirest.get("https://partner.example.com/api").asStringAsync().get()
// Before: the server receives 1 request, and the script gets a ConnectionClosedException
// After:  the server receives 2 requests, and the script gets a ConnectionClosedException
```

What to do: check that the request is safe to send twice.

## Async timeout messages

When an async request times out, the error message will change, but the exception type will remain the same.

```
import java.util.concurrent.ExecutionException
try {
    Unirest.get("https://partner.example.com/api").asStringAsync().get()
} catch (ExecutionException e) {
    e.cause.message   // Before: "30000 milliseconds timeout on connection http-outgoing-3 [ACTIVE]"
                      // After:  starts with "Read timed out"
}
```

What to do: check the type of the exception instead of its message.

```
if (e.cause instanceof SocketTimeoutException) {
    // the request timed out
}
```

## Async calls in parallel

When several async requests run at the same time, each request now has its own independent timeout. One request no longer affects when another one times out.

```
def orders = Unirest.get("https://partner.example.com/orders").asStringAsync()
def users = Unirest.get("https://partner.example.com/users").asStringAsync()
// Before: activity on one request could make the other time out slightly earlier
// After:  each request is timed on its own
```

What to do: nothing, unless your script depends on exactly when a request times out.

## Superclass of the response headers

The response headers will still be a `HashMap`, but there will be another class in between.

```
headers.getClass().superclass == HashMap   // Before: true
                                           // After:  false
```

What to do: use `headers instanceof Map`, which is true before and after.

## Changes that depend on the server

TThese changes depend on how the server you call behaves. Any script that makes HTTP requests could be affected, and we can't list those scripts in the report. We don't expect them to affect requests to Jira or Confluence, except for the last change.

## Retries and the Retry-After header

When a server returns certain errors, such as `429` or `503`, ScriptRunner waits and then sends the request one more time. The server can tell ScriptRunner how long to wait in a `Retry-After` header. Today, ScriptRunner only recognises some spellings of that header name. After the upgrade, it will recognise all spellings, regardless of capitalisation. This can change how long ScriptRunner waits and whether it retries the request.

```
Unirest.post("https://partner.example.com/orders").body(payload).asString()
// The server answers 429 with "RETRY-AFTER: 3"
//   Before: the request is sent again after 1 second
//   After:  the request is sent again after 3 seconds
// The server answers 429 with "RETRY-AFTER: 0"
//   Before: the request is sent again after 1 second
//   After:  the request isn't sent again, and the script gets the 429
// The server answers with a non-standard status of 530 or above, with "Retry-After: 1"
//   Before: the request isn't sent again, and the script gets the error
//   After:  the request is sent again after 1 second
```

What to do: if a request must never be sent twice, for example because it creates an order, turn these retries off while you send it.

```
import io.github.openunirest.http.options.Options
Options.disableAutomaticRetry()
try {
    Unirest.post("https://partner.example.com/orders").body(payload).asString()
} finally {
    Options.enableAutomaticRetry()
}
```

## Content-Length on GET requests

`GET` requests will carry a `Content-Length: 0` header.

```
Unirest.get("https://partner.example.com/api").asString()
// The server receives
//   Before: no Content-Length header
//   After:  "Content-Length: 0"
```

What to do:usually nothing. If a server or firewall rejects the request, ask its administrators to allow the `Content-Length` header on `GET` requests.

## 100 Continue responses

A server can send a `100 Continue` response before sending its real answer. In that case, the script receives the `100` status, and the real answer appears in the response body as plain text.

```
// The server sends "100 Continue", then "200 OK" with the body "A"
def response = Unirest.get("https://partner.example.com/api").asString()
response.status   // Before: 200
                  // After:  100
response.body     // Before: "A"
                  // After:  "HTTP/1.1 200 OK ... A"
```

What to do:if your script sets an `Expect` header, remove it, because that header asks the server to send `100 Continue`. If the server sends `100 Continue` without being asked, ask the server administrators to disable that behaviour.

## Old-style cookies

Some older servers set cookies with a `set-cookie2` header instead of `Set-Cookie`. If that header's name is in lowercase and the cookie is for a different port from the one your script called, the cookie will no longer be stored. Cookies sent with `Set-Cookie` aren't affected.

```
// The server answers the first request with
//   set-cookie2: session=abc; Version=1; Path=/; Port="8080"
Unirest.get("https://partner.example.com/login").asString()
Unirest.get("https://partner.example.com/api").asString()
// Before: the second request sends the session cookie
// After:  the second request doesn't send it
```

What to do: read the cookie from the first response and send it yourself.

```
def login = Unirest.get("https://partner.example.com/login").asString()
def cookie = login.headers.getFirst("set-cookie2").split(";")[0]   // "session=abc"
Unirest.get("https://partner.example.com/api").header("Cookie", cookie).asString()
```

## Invalid response headers

If a response contains a header line without a colon, that line will be ignored and no exception will be thrown.

```
// One of the header lines in the response is just "Garbage"
Unirest.get("https://partner.example.com/api").asString()
// Before: UnirestException, caused by "Invalid header: Garbage"
// After:  the script gets the response, without that line
```

What to do: nothing, unless your script uses that exception to spot a bad response. In that case, check the status and the body instead.

## Responses cut off part-way

If the connection closes before the full response arrives, the error message will change. In some cases, the script will now receive an exception instead of a partial response. This can happen with any request, including requests to Jira and Confluence.

```
import io.github.openunirest.http.exceptions.UnirestException
try {
    Unirest.get("https://partner.example.com/api").asString()
} catch (UnirestException e) {
    // The connection closes in the middle of the body
    e.message   // Before: ends with "Truncated chunk (expected size: 5; actual size: 2)"
                // After:  ends with "chunked transfer encoding, state: READING_DATA"
}
// The connection closes while the headers are still arriving
//   Before: the script can get a response with only some of the headers and no body
//   After:  the script gets a UnirestException
```

What to do: catch `UnirestException`, and don't rely on the text of the message.
