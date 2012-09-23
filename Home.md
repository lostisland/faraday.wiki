# Faraday — your HTTP client on Rack

[Faraday][] is an HTTP client lib that provides a common interface over many adapters (such as Net::HTTP) and embraces the concept of Rack middleware when processing the request/response cycle.

For talking to APIs in a secure way (HTTPS), see [[Setting up SSL certificates]].

2012 will be the year of Faraday.  Check out the [[Roadmap]].

Upgrading, check out the new [[Changelog]] (regarding 0.8 and above).

## Middleware

Apart from bundled request/response middleware that comes with Faraday, these 3rd-party project provide extra middleware:

* [faraday_middleware][] (oauth requests, response parsing, caching, and more)
* [faraday-stack][] (follow redirects, response parsing, and other) – **deprecated** in favor of faraday_middleware
* [faraday_yaml][] (YAML request/response parsing)

## Projects using Faraday

Listed alphabetically:

* [dm-faraday-adapter][] (experimental)
* [freckly][]
* [GitHub Services][]
* [her][]
* [instagram][]
* [oauth2][]
* [pandastream][]
* [Tinder][]
* [twitter][]
* [vk-ruby][]

[faraday]: https://github.com/technoweenie/faraday
[faraday-stack]: https://github.com/mislav/faraday-stack
[faraday_middleware]: https://github.com/pengwynn/faraday_middleware
[faraday_yaml]: https://github.com/dmarkow/faraday_yaml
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