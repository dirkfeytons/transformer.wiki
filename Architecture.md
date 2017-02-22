After the [Introduction](https://github.com/dirkfeytons/transformer/wiki/Introduction) it should hopefully be clear in what context Transformer was created. Here we'll go into more detail on the architecture of Transformer.

# System Architecture

Here's a graphical representation of how Transformer fits in a network device running OpenWrt or LEDE:

![system architecture](https://github.com/dirkfeytons/transformer/blob/master/doc/system_architecture.png)

* Transformer is a separate daemon and cwmpd talks to it over a (Unix domain) socket.
* Clients like cwmpd send it requests very similar to the TR-069 RPCs like _GetParameterValues_, _SetParameterValues_, ... and will receive responses that are following the semantics for those RPCs.
* Transformer core is a framework that provides the infrastructure for a data model suitable for TR-069.
* The actual data model contents is provided by mappings.
* The idea is that mappings shouldn't have to know much about TR-069 and TR-106 semantics because that is taken care of by Transformer.
* To add an objecttype to the data model a mapping has to register a description of it. This consists of two parts:
    * The metadata of the objecttype. This metadata can be generated offline using a tool that is provided along with Transformer. This tool reads the official data model descriptions provided by Broadband Forum in XML format and outputs a suitable structure for use in a mapping.
    * Logic that maps the objecttype and its parameters to the actual data in the system. In an OpenWrt/LEDE system this usually means reading/writing UCI config files for persistent configuration and ubus for state and statistics. This logic can be as simple or as complex as needed; it depends on how well the standard data model matches with how this is configured or implemented on the device.
* Transformer is written in [Lua](http://www.lua.org/) 5.1. There are several reasons for that:
    * Implementing a data model involves a lot of string manipulation. Doing that in C is tedious and rather error prone (memory leaks, segfaults).
    * Lua allows the code to focus more on the functionality than on low level details.
    * Lua code is easier to test in a unit/functional way.
    * Because Lua code does not require a compile and link step it allows direct editing and testing on the device itself.
    * The dynamic type system of Lua provides more flexibility to extend APIs without breaking backwards compatibility. It also avoids having to define all kinds of data structures upfront, leading to e.g. "union hell".
    * For a scripting language Lua is very fast, lean and easy to connect to C libraries.
    * Lua features like closures and coroutines allow for nice clean code.

# Transformer Architecture

Let's go a bit more into detail on how Transformer is structured.

## Building Blocks

Here's a more detailed look at the different parts of Transformer.

![Transformer architecture](https://github.com/dirkfeytons/transformer/blob/master/doc/transformer_architecture.png)

* The real core of Transformer is a collection of Lua modules with the _client API_ as the public interface. On top of this interface a _main_ is written. This main intializes the core based on configuration read from UCI and effectively exposes the client API over a Unix domain socket in the abstract namespace. It uses `uloop` as event loop implementation (mainly because that made it trivial to make it possible for mappings to listen for ubus events, but more on that in the section about eventing).
* Upon initialization the Transformer core will read all files ending in `.map` from the specified locations and execute them. These mappings will initialize themselves and register their objecttypes with Transformer, more specifically in the _typestore_.
* When the client API is invoked most of the actual processing is done in the _navigation_ module. Based on which request is done, its arguments and the metadata available in the typestore this module will navigate the instantiated data model, invoke mapping API functions as needed and return the data.
* While navigating the data model or processing the request it will be needed to store some information about the data model persistently. One example of such data are the instance numbers (and aliases) of the objects in the data model. The assignment and keeping track of the highest instance number ever assigned to an instance of a certain objecttype under a particular parent object is the responsibility of Transformer. This information is stored in an [SQLite](http://sqlite.org/) database and the _persistency_ module takes care of that.
* One of the functions in the client API is (un)subscribing to events from the data model. Managing the subscriptions and tracking data model changes in order to send out events is done by the _eventing_ module.
* Last but not least: the _commit & apply_ module deals with ensuring the right daemons are triggered when relevant configuration has changed.
* The core of Transformer is fairly agnostic of the system on which it runs; there are no hard dependencies on specific OpenWrt/LEDE components. However, while developing mappings for devices running OpenWrt/LEDE there will be a lot of code that interacts with UCI and ubus. After a while the same pieces of code are appearing everywhere so according to the [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself) principle we've made some _helpers_ that abstract some low level details. For some historic reason in the code these are referred to as _mappers_.
* To talk to Transformer as a client there are two libraries available: a Lua module (named _datamodel_) and a C library (named _libtransformer_). Both expose an API similar to the client API and will take care of serializing the request, sending it to Transformer, deserialize the response and return it to the caller.

If you want to know how each Lua module of the implementation interacts with other modules you can run `./scripts/internal_deps.lua` from the root of the repository. It will generate a `deps.dot` file that can be turned into an image depicting all the module dependencies using a command like `dot -Tsvg -o deps.svg deps.dot`.

## Client API

## Persistency

## Commit & Apply

## Eventing

## Mapping API
