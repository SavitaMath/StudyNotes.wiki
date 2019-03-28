Dependency Injection:
Startup Class:
1. Startup(): cosntructor
1. ConfigureServices(IServiceCollection services) : configure services used to configure dependency injection container.
Order of registering services don't matter, they can occur any where in the configureServices method, unless we have multiple implementation of interfaces
ex: services.AddTransient<School>();
ex: services.AddTransient<IEmployee,Employee>();
This registers the service with a transient lifetime
The AddTransient overload has two generic arguments. The first, is the abstract type, the IEmployee interface. This is a type, which application code can depend on.
The second parameter is the implementation type, which is the concrete Employeeclass. This is the type of the object that the container will create and return when resolving a request for an IEmployee 

IServiceCollection( use to configure dependency injection container,
register and configure (DI)) vs IServiceProvider(Resolve service instances, mechanism to get service at run time)

2. Configure(): which is used to set up the application middleware pipeline

Advantages of DI:
1. loose coupling of components
2. Promotes logical abstraction of components
2. Clean code,more readability
4. support Testing

Identifying Dependencies : 
1. locate for new key word usage
2. is the object a dependency? :  If the controller calls methods on the object, and the object is required in order for the consuming code to perform its responsibility, then your controller is dependent upon it.

3. Apply dependency inversion :Once you identify a dependency, you can apply the dependency inversion principle and require that the dependency be injected via the constructor.

4. Register the service:Remember that you must also register the service with the container and that failing to do so will result in an exception being thrown at runtime

Coding to interfaces:
A good option is to clean this code up, invert the control of instantiation of the WeatherForecaster instance, and take advantage of dependency injection.The dependency inversion principle recommends that our classes rely on abstractions rather than implementation

Inverting Control with Constructor Injection
Constructor injection provides a way for dependencies to be passed into the class via the constructor rather than being created inside the class itself. This is achieved by making all dependencies of the class parameters of a constructor

The dependency injection container must be configured when the application starts by registering services with it. In ASP.NET Core, we use an IServiceCollection to register our application services. Any services which we expect to be injected by the container must be added to the IServiceCollection. The services you register with the IServiceCollection would like to be resolvable from the IServiceProvider once it has been built. In ASP.NET Core, the most common place to register services with the container is in the ConfigureServices method of the Startup class

A dependency injection container, sometimes referred to as an inversion of control or IOC container, is a software component which manages the instantiation and configuration of objects.

But as your application grows, using one can simplify the management of all of your dependencies, including their lifetimes. Services are registered with the container at startup and resolve from the container at runtime whenever they are required. The container is responsible for creating and disposing of instances of the required services on demand, maintaining them for a specified lifetime

primitive types and strings should not be used in DI container

FeatureConfigurations.cs:  Contains class with simple properties.
public class FeatureConfiguration{
public bool EnableWeatherForeCast{get;set;}
}

appsettings.json
{
"Features":{
"EnableWeatherForecast":true
}
}

startup.cs:
configureServices(IServiceCollection services){
services.Configure<FeatureConfiguration>(Configuration.GetSection("Features"));

EmployeeController:
private readonly FeaturesConfiguration _featureConfiguration;
private readonly IEmployee _employee;
public Employee(IEmployee employee,IOptions<FeaturesConfiguration> options){
_featuresConfigurations=options.value;
_employee=employee;
}

//code 
if(_featuresConfiguration.EnableWeatherForecast){}

**Service LifeTime**
when register with container , service lifetime must be chosen for the service. 

1. Transient :Created each time when requested.
Not required to be thread -safe, potentially less efficient (memory need to allocated for each instance and therfore it gives additional work to garbage collector)
2. Singleton :Created once for the lifetime of the applicaton
3. Scoped : Created once per request






