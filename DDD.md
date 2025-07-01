# Domain-Driven Design (DDD)

## Bus

## Query

Data retrieval : get user profile.

Workflow:
- a query is dispatched
- the query handler catched it
- it use a read-model
- it returns some data

## Command

Data modification : create an user profile, modify its password

Workflow:
- a command is dispatched
- the command handler catched it
 - it instantiate the agregate using the repository
 - it invoke a method on the aggregate root (the agregate root invoke some entity method)
 - it retrieve the generated events
 - it dispatches these events
 - it persist the agregate using the repository

One or more policy can then catch the event and trigger another query.

## Repository

## Agregate