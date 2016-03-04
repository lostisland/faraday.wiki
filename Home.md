# Faraday — your HTTP client on Rack

[Faraday][] is an HTTP client lib that provides a common interface over many adapters (such as Net::HTTP) and embraces the concept of Rack middleware when processing the request/response cycle.

For talking to APIs in a secure way (HTTPS), see [[Setting up SSL certificates]].

<del>2012</del> 2013 will be the year of Faraday.  Check out the [[Roadmap]].

Upgrading, check out the new [[Changelog]] (regarding 0.8 and above).

## Middleware

Apart from bundled request/response middleware that comes with Faraday, these 3rd-party project provide extra middleware:

* [faraday_middleware][] (oauth requests, response parsing, caching, and more)
* [faraday-stack][] (follow redirects, response parsing, and other) – **deprecated** in favor of faraday_middleware
* [faraday_yaml][] (YAML request/response parsing)
* [faraday_middleware-parse_oj][] (JSON response parsing with [Oj][])
* [faraday_utf](https://github.com/zinenko/faraday_utf) middlewares for processing utf
* [faraday-request-timer](https://github.com/canaryup/faraday-request-timer) (adds request time to responses)
* [faraday-http-cache](https://github.com/plataformatec/faraday-http-cache)(caching)

## Adapters

External repositories for faraday adapters:

* [dm-faraday-adapter][] (experimental)
* [rack-client] [] (>= v0.4.2)

## Projects using Faraday

Listed alphabetically:

* [freckly][]
* [GitHub Services][]
* [her][]
* [instagram][]
* [oauth2][]
* [pandastream][]
* [Tinder][]
* [travis][]
* [twitter][]
* [vk-ruby][]
* [vkontakte_api][]

[faraday]: https://github.com/lostisland/faraday
[faraday-stack]: https://github.com/mislav/faraday-stack
[faraday_middleware]: https://github.com/lostisland/faraday_middleware
[faraday_yaml]: https://github.com/dmarkow/faraday_yaml
[faraday_middleware-parse_oj]: https://github.com/7even/faraday_middleware-parse_oj
[Oj]: https://github.com/ohler55/oj
[twitter]: https://github.com/jnunemaker/twitter
[her]: https://github.com/remiprev/her
[instagram]: https://github.com/Instagram/instagram-ruby-gem
[Tinder]: https://github.com/collectiveidea/tinder
[freckly]: https://github.com/railslove/Freckly
[GitHub Services]: https://github.com/github/github-services
[dm-faraday-adapter]: https://github.com/lgierth/dm-faraday-adapter
[pandastream]: https://github.com/pandastream/panda_gem
[oauth2]: https://github.com/intridea/oauth2 "A Ruby wrapper for the OAuth 2.0 protocol"
[vk-ruby]: https://github.com/zinenko/vk-ruby "Ruby wrapper for vk.com API."
[vkontakte_api]: https://github.com/7even/vkontakte_api "Ruby-adapter for VKontakte API"
[travis]: https://github.com/travis-ci/travis "Travis CI command line client and Ruby library"
[rack-client]: https://github.com/halorgium/rack-client