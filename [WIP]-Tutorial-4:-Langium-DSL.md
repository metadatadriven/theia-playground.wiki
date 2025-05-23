🚧This tutorial is unfinished and work-in-progress🚧

# Introduction: What is Langium?

[Langium](https://langium.org/) is a DSL (Domain Specific Language) library. It allows us to define a grammar for a textual language, and convert that grammar into code that support "programming" in the custom language.

In this branch we are going to explore how to incorporate Languim into Theia, and how to create a simple grammar and use it.

# Prerequisite: Model Hub

Before getting into Langium, we need to understand the [EMF.Cloud Model Hub](https://eclipse.dev/emfcloud/documentation/modelhub/)

```mermaid
classDiagram
Application *-- ModelHub : context
```

A model hub context can be a constant string, or a dynamic value that take the current editor into account (e.g. folde path, app ID, etc.)

# Model Hub Steps

1. Fork or Branch off [main](https://github.com/metadatadriven/theia-playground/tree/main).
2. NOTE that this branch [experiment/model-hub](https://github.com/metadatadriven/theia-playground/tree/experiment/model-hub) is where this tutorial code is
3. 
