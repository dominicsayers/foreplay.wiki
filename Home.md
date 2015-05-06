Welcome to the foreplay wiki!

```
roles.select do |r, i| 
  r != DEFAULTS_KEY && r != filters['role']
end.map do |r, i| 
  Foreplay::Engine::Role.new(
    environment,
    mode,
    build_instructions(r, i)
  ).threads
end.flatten.each(&:join)
```
