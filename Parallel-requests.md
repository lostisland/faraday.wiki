# Making parallel HTTP requests

## Simple parallelism

Note about picking the right adapter.

~~~ rb
conn.in_parallel do
  resp1 = conn.get('/one')
  resp2 = conn.get('/two')
end
~~~

Note about at which point response bodies are available.

## Advanced use

Using the manager directly.

~~~ rb
conn.in_parallel(manager) do ...
~~~

## Explicitly setting the default parallel manager

~~~ rb
conn = Faraday.new :parallel_manager => manager
~~~