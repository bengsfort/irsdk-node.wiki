The `irsdk-node` package is split into 3 different packages:

- The core library (`irsdk-node`)
- The native library (`@irsdk-node/native`)
- The types library (`@irsdk-node/types`)

This is the case to increase the usability and flexibility of what `irsdk-node` offers. The main goal of `irsdk-node` was to make consuming the iRacing SDK via Node.JS easier and safer. Anybody using the library should be able to focus on how to make what they making -- not how to get data. Originally this meant that everything was in one package, but as time went on the decision was made to split up the different pieces of the library so that it could serve different use cases -- the core library for people that want a "batteries included" experience, the native library for the people who want to own the data themselves, and the types library for people who just want some accurate iRacing SDK types for an added layer of safety over however they are consuming the SDK via JavaScript/Typescript.

These libraries have the following dependency structure:

```mermaid
flowchart TD
    A[irsdk-node]
    B["@irsdk-node/native"]
    C["@irsdk-node/types"]

    A --Depends on--> B
    A --Depends on--> C
    B --Depends on--> C
```

## `irsdk-node`

The main `irsdk-node` package serves as a light API around the node-version of the SDK. It aims to handle as much boilerplate as possible to ensure a smooth SDK data consuming experience. It should not do any more than that -- it should just serve as a way to easily consume the iRacing SDK data without having to worry about the details.

Because of this goal, it re-implements a lot of the methods of the native library but with built-in caching and safety checks. If not for those, it should mirror the native packages API almost directly.

## `@irsdk-node/native`

The `@irsdk-node/native` package is the core piece of the ecosystem that actually consumes and exposes the iRacing data. It is made up of a C++ node.js addon that consumes and exposes the SDK data via an API that attempts to mirror the existing iRacing SDK API. This was originally separated into an independent library so that the native portion could be de-coupled from the main library, which is really important in situations where someone might be running an app that depends on the library on a platform that does not support iRacing (unix systems, for example). While this might sound unreasonable, it was a legitimate issue that occurred multiple times when multiple people were trying to iterate on the UI of `irsdk-node` powered apps on non-windows systems. Without the capability of masking the native C++ addon behind an optional dependency, these apps were then only runnable on Windows platforms, which was a major inconvenience and in some cases blockers.

While this library was abstracted to essentially enable mocking, the abstract means that the core, underlying C++ addon that exposes the SDK is available for anyone to use to build their own middle-layers on top of, enabling people to own even more of their stack.

## `@irsdk-node/types`

When `@irsdk-node/native` was being abstracted, a similar need spawned to be able to access all of the generated (and hand-migrated) SDK Typescript types not only across platforms, but across packages. Exposing all of the types from the main `irsdk-node` package would lead to a circular dependency between `irsdk-node` and `@irsdk-node/native`, and moving types into the `@irsdk-node/native` package would completely nullify one of the main benefits of splitting the packages: being able to use/reference the iRacing SDK types in non-Windows platforms as well as referencing the types directly within non-node.js environments (for example, the rendering process of an Electron app). To keep a clear separation, this was then split out into it's own package.