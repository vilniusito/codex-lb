## Why

An exhausted Desktop login can block submission before the model request reaches codex-lb. An existing upstream conversation can also retain an exhausted account as its owner.

## What changes

Port the opt-in Desktop quota relay and the bounded retained-context quota recovery to the current integration branch. Reconcile startup, settings, and upstream replay contracts. Treat Windows Desktop and Android Remote compatibility as unverified until tested with the existing paired account.
