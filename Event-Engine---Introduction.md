> This page is currently incomplete.

# Event Engine
## Introduction

## Contents:
* [What is the Event Engine?](#what-is-the-event-engine)
    * [In a nutshell...](#in-a-nutshell)
* [Uncoupled Modular Design](#uncoupled-modular-design)

### What is the *Event Engine*?
#### In a nutshell...
The *LKSL Event Engine* is a system to enable *entirely uncoupled* communication between *Modules* in your system (*which may consist of a single application/service on one physical device, multiple applications/services on the same device, or even multiple applications/services across multiple device... even on different platforms*).

#### Uncoupled Modular Design
The *Event Engine* is intended to facilitate *uncoupled* communications between separate *Modules*. These *Modules* are take the form of *Event Threads*, each *Event Thread* taking responsibility for processing its own *Queue* and *Stack* of *Events*.

The idea is that a program consisting of three modules (*ModuleA, ModuleB, and ModuleC respectively*) can exchange information between each of those three modules, *without any of them having any awareness of the existence of the others*.

> *ModuleA* dispatches an *Event*, the *Event Type* for which *ModuleB* has a registered *Event Listener*.
*ModuleC* also has a registered *Event Listener* for the *Event Type* of the instances being dispatched by *ModuleA*.

All three modules need to be aware of that particular *Event Type*, but they need not be aware of each other.

Better still, if we decide to extend our application with new functionality based on the *Information* contained in the aforementioned *Event Type*, we could introduce *ModuleD*, again with an *Event Listener* interested in the *Event Type* for which *ModuleA* is dispatching instances.
Best of all, this new functionality can be introduced without having to make *any* modifications to the existing *Modules*.

