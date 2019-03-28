Dependency Injection:
Startup Class:
1. Startup(): cosntructor
1. ConfigureServices(IServiceCollection services) : configure services used to configure dependency injection container.
Order of registering services don't matter, they can occur any where in the configureServices method, unless we have multiple implementation of interfaces
ex: services.AddTransient<IEmployee,Employee>();

IServiceCollection(register and configure (DI)) vs IServiceProvider(Resolve service instances, mechanism to get service at run time)

2. Configure(): used to set up to configure application middle ware pipeline

Advantages of DI:
1. loose coupling of components
2. Promotes logical abstraction of components
2. Clean code,more readability
4. support Testing



