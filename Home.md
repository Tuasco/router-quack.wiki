# 🦆 Welcome to the router-quack wiki!

After starting as a networking class project, router-quack aims to evolve to become a seasoned **general purpose network configuration tool**, supporting as many RFCs and vendors as possible while having **reasonable defaults** and an **intuitive interface/syntax**.

## How can I use it?

For basic installation and CLI usage, please refer to the [README](https://github.com/Tuasco/router-quack/blob/main/README.md).

To start writing configuration intents, you must write them in [YAML](https://yaml.org/). You can find the documentation [here](https://github.com/Tuasco/router-quack/wiki/Documentation).

## Architecture

First, router-quack takes inputs. Those are mostly **intent files**, but also **flags** (i.e. to enable strict mode). Then, when you execute the program, the intent files go through a *pipeline* with multiple steps, namely:
1. **Parsers**, to serialise the data into objects, easier to work with
1. **Validators**, to make sure the intent files make sense
1. **Processors**, to automatically generate and resolve missing pre-device configuration
1. **Configuration file writers**, to generate the configuration files that go into individual device.

## What is next?

Currently and for the foreseeable future, we will stick to a couple of **rules** and **goals**. Naturally, once the goals have been achieved, new ones are to come, and rules and restrictions are to be lifted.

### 🛑 Restrictions

- Configuration generation and deployment only
- Native CLI commands only
- Strong focus on Cisco's IOS
- Unsupported legacy protocols

> [!NOTE]  
> I won't hear it, RSVP is legacy 😤.

### 🎯 Goals

- Support basic AS and inter AS setups
- Support L2VPN
- Simple configuration
- If your config isn't too exotic, the defaults will suit you