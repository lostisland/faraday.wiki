# Faraday — Rack for your HTTP client needs

[Faraday][] is an HTTP client lib that provides a common interface over many adapters (such as Net::HTTP) and embraces the concept of Rack middleware when processing the request/response cycle.

## Middleware

Apart from bundled request/response middleware that comes with Faraday, these 3rd-party project provide extra middleware:

* [faraday_middleware][]
* [faraday-stack][]

## Projects using Faraday

* [twitter][]
* [instagram][]
* [indextank][]

[faraday]: https://github.com/technoweenie/faraday
[faraday-stack]: https://github.com/mislav/faraday-stack
[faraday_middleware]: https://github.com/pengwynn/faraday_middleware
[twitter]: https://github.com/jnunemaker/twitter
[instagram]: https://github.com/Instagram/instagram-ruby-gem
[indextank]: https://github.com/flaptor/indextank-rb