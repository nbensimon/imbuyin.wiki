This is a brief introduction to Elixir/Erlang and and the Phoenix (web framework). Also includes a small collection of good learning resources.

# On Elixir/Erlang

I write "Elixir/Erlang" because as you'll soon learn, Elixir was built on the Erlang Virtual Machine ("The BEAM"). Elixir is byte-code compatible (it uses the same machine instructions) with Erlang, and thus the two can be used interchangeably. You'll often see Erlang modules/libraries referenced in Elixir like `:module.function()`. Because of this close relationship, many resources that apply to Erlang and the VM can also be used for Elixir.

You can think of Elixir as an evolution of Erlang: it has a Ruby-like syntax (much friendlier than Erlang's Prolog-inspired syntax), metaprogramming, and excellent tooling built around it (mix). Mix deserves a lot more space here, but since we're all familiar with Python, you can think of `mix` as being a super-charged equivalent to `pip`. It's used for package and dependency management, running your test suite, compiling code, and running code, among other things. It's a one-stop shop for managing the project, and I think you'll really come to love it like I have.

Architecture in Elixir/Erlang is simple, but powerful. "Modules" can be thought of as the basic unit of architecture (putting aside OTP and supervision trees) in Elixir applications. Modules can have sub-modules, and a function can only live in a module. Processes run code sequentially — from top to bottom — in a given function when invoked. 

The other big part of Elixir/Erlang is OTP. OTP used to stand for "Open Telecom Platform", but it's really just a name now without too much relation to telecommunications. OTP is a collection of libraries for concurrency. It allows for supervision trees, where failed code paths can be orchestrated in complex ways to handle failure cases. There is an oft-recited slogan of "let it fail" in Elixir. It's hard to understand at first, but it means that we design our programs to succeed on the happy paths, and if designed with OTP, we can handle all failure cases so that the system can withstand all kinds of unknowns. 

The other really cool thing about the BEAM VM is that it allows for effortless concurrency and parallelism. We can design our code to run on as many or as few processors and scale to the available resources. Because Elixir is a functional language that does not allow for mutable data, we can use **Tasks** and **Processes**, to offload things that can happen at the same time to other lightweight processes (the BEAM can have hundreds of thousands or millions of these) to be scheduled on other cores. Very powerful stuff.

# Phoenix

Phoenix is a web framework. It is highly modular, so you just get what you need, and nothing else. Don't need a database? Maybe no HTML templates? No problem. It's designed for highly concurrent applications and excels at [websocket][] handling. It provides structure for our projects (more like Django, less like Flask), but isolates its involvement to purely the web interface. There are a number of talks and blog posts you can find around the idea that "Phoenix is not your application". Phoenix is the web interface, and it calls into your application for processing when appropriate. 

You'll quickly find that with functional programming, we have to form pipelines to transform our data. HTTP applications are a great domain for this kind of paradigm, and Phoenix, along with [Plug][] (a composable standard or protocol for web application communication), facilitates this effortlessly.

The Phoenix documentation online is great, and the [library][] itself is an example of outstanding code quality.

[websocket]: https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API
[Plug]: https://github.com/elixir-plug/plug
[library]: https://github.com/phoenixframework/phoenix

# Resources 

## Online (free) resources
* [Elixir homepage](https://elixir-lang.org/)
* [Elixir language official guide](https://elixir-lang.org/getting-started/introduction.html)
* [Elixir learning resources](https://elixir-lang.org/learning.html)
* [Official Phoenix guide](http://phoenixframework.org/)

## Books
* [Programming Elixir 1.3](https://pragprog.com/book/elixir13/programming-elixir-1-3) (update for 1.6 just landed), by Dave Thomas (formerly a big proponent of Ruby and one of the Agile manifesto authors) - I'm currently working through this one after a couple other resources. It's really well written and a great introduction to the language. Pragmatic Shelf also gives free updates after you buy an ebook.
* Programming Phoenix, by Chris McCord and José Valim
* Elixir in Action – Sasa Juric – next on my list after Programming Elixir. Deeper Elixir/Erlang, some info on the BEAM, somem info on OTP.
  - Sasa Juric is a super sharp Elixir/Erlang developer. His [Solid Ground](https://www.youtube.com/watch?v=5SbWapbXhKo) talk he did for Elixir Daze 2017 is well worth the 30 mins. A good overview of what makes Elixir/Erlang special.

* The Little Book of Elixir and OTP – Benjamin Tan – More details on OTP. Expects you to know Elixir.

## Elixir Practice

* [Etudes for Elixir](http://chimera.labs.oreilly.com/books/1234000001642) - free O'Reilly book with exercises that teach you how to write idiomatic Elixir.
* [exercism.io](http://exercism.io/) - practice problems you download and submit with a CLI client. After completing and submitting an exercise, you can view others' solutions to the same problems.

## Mix Cheatsheet

Some commonly used commands for managing your Elixir/Phoenix application with `mix`:

* See all defined routes:
  
    `$ mix phx.routes`

* Run your tests
  
    `$ mix test`

* Run the Phoenix backend (development mode - changes are detected and recompiled on the fly)
  
    `$ mix phx.server`

* Fetch and compile project dependencies:

    `$ mix deps.get`

* Compile the application

    `$ mix compile`

* See if your packages (as defined in `mix.exs`) are out of date:

    `$ mix hex.outdated`

* Compile app and drop into the IEx shell:

    `$ iex -S mix`