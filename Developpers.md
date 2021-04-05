# Introduction
We encourage anyone that wants to try and help to do so in any way they can! We are open source and appreciate any help.

# Patterns
## Dependency Injection
We use the dependency injection pattern as recommended by Microsoft.
https://docs.microsoft.com/en-us/dotnet/core/extensions/dependency-injection#:~:text=.NET%20supports%20the%20dependency%20injection%20%20%28DI%29%20software,is%20an%20object%20that%20another%20object%20depends%20on.

## MediatR
https://github.com/jbogard/MediatR

## Domain Driven Design
Crude Summary:
- The Domain defines what the application is about : interfaces, objects, etc. There is no logic in this layer.
- The Application defines how the application works : handlers, services, etc.
- The Infrastructure defines how we communicate with external tools : Poe Api, poeprices.info, poe.ninja
- The Persistence defines our internal database access.
- The Localization project contains centralized translations.
- The Presentation projects is to finally make the views for our apps.

# Getting Started
When developping, we recommend using the Sidekick.Presentation.Blazor project (not Electron). It compiles a lot faster. You will need to access the webpage manually through your browser though.

If you are creating additional pages, feel free to add it to the Home screen. This view is there to help us developers be more efficient.

## Supported Tools
- Visual Studio 2019
- Visual Studio Code

# Resources
## Official Path of Exile API
[Swagger](https://app.swaggerhub.com/apis/Chuanhsing/poe/1.0.0)