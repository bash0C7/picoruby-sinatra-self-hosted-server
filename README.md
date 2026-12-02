# picoruby-sinatra-self-hosted-server

Self-hosted Sinatra (`App.run!`) for
[PicoRuby](https://github.com/picoruby/picoruby), on top of
[picobrick](https://github.com/bash0C7/picobrick).

[`picoruby-sinatra-covers`](https://github.com/udzura/picoruby-sinatra-covers)
brings Sinatra 4.2.1's `Sinatra::Base` to PicoRuby and leaves the
self-hosted server out of scope. This gem makes `App.run!` start picobrick.

## Installation

In your PicoRuby build config:

```ruby
conf.gembox "mruby-posix"
conf.gembox "minimum"
conf.gem core: "picoruby-bin-picoruby"
conf.gem github: "bash0C7/picoruby-securerandom", branch: "main"
conf.gem github: "udzura/picoruby-sinatra-covers"
conf.gem github: "bash0C7/picoruby-sinatra-self-hosted-server", branch: "main"
```

The order matters, and these must not come before this gem:

- `picoruby-require`, so not the `core` gembox. `mruby-mustermann` (from
  `picoruby-sinatra-covers`) defines a no-op `require` only when none
  exists yet; with `picoruby-require` first, the VM fails to start with
  `cannot load such file -- mustermann/error`.
- `picoruby-socket` or `picoruby-picobrick` as entries of their own. This gem pulls
  them in after `picoruby-sinatra-covers`.

`picoruby-securerandom` must come before `picoruby-sinatra-covers`, which
calls `SecureRandom.hex` while it loads.

This gem depends on `picoruby-sinatra-covers`, `picoruby-picobrick` (fetched from
GitHub), `mruby-errno`, and `mruby-io`.

## Usage

```ruby
class App < Sinatra::Base
  get "/hello/:name" do
    "Hello, #{params[:name]}"
  end
end

App.run!
```

```sh
$ picoruby app.rb &
== Sinatra (v4.2.1) has taken the stage on 4567 for production with backup from Picobrick
$ curl http://127.0.0.1:4567/hello/picobrick
Hello, picobrick
```

The gems are loaded when the VM starts, so the app needs no `require`.

This gem sets these `Sinatra::Base` defaults; an app can override them with
its own `set`:

| Setting | Value |
|---|---|
| `server` | `%w[picobrick]` |
| `traps` | `false` (PicoRuby's `Kernel` has no `at_exit`) |

It also defines `Kernel#warn` (writing to `$stderr`) when the VM has none.

## Bundled: picoruby-loaderror-reset

`picoruby-require` defines `LoadError < StandardError` unconditionally,
after `picoruby-sinatra-covers` has defined its own `LoadError`, which ends
in a superclass mismatch. `sub/picoruby-loaderror-reset` removes the
`LoadError` constant between the two. This gem places it right after
`picoruby-sinatra-covers` through its dependency order.

## License

MIT
