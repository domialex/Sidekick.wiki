# Domain Driven Development
We are using the Domain driven development approach for the application.

## Domain Layer
The domain layer answers the question "What?". Here we declare all objects and services that need expain what the application is about. Our domain objects should be our own and not rely on external tools to dictate how we structure our data.

What we typically find in this layer are:
- service interfaces;
- object declarations;
- commands;
- queries;
- notifications;

What we will not find are:
- service implementations;
- json deserialization logic (i.e. JsonPropertyName);
- command, query and notification handlers;

## Application Layer
The application layer answers the question "How?". In this layer we will find the implementations of the domain. The implementations found here are totally independent and should not rely on any third party files or api.

What we typically find in this layer are:
- service implementations;
- command, query and notification handlers;

What we will not find are:
- api calls;
- json deserialization logic;
- database logic;

## Infrastructure Layer
The infrastructure layer is similar to the application layer, but it interacts with third party systems like external apis and files. Some external tools may have different data structure than we do in our domain. This layer should convert the data from the api structure to our own domain structure.

What we typically find in this layer are:
- service implementations with external dependencies;
- command, query and notification handlers with external dependencies;
- json deserialization logic;

What we will not find are:
- database logic;

## Persistence Layer
The persistence layer is our database layer. This is where we implement our repositories to store data.

What we typically find in this layer are:
- repository implementations;

## Presentation Layer
The last layer is the layer in which we present to the user. This is our UI.