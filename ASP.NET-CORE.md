## Dependency Injection In ASP.NET CORE (pluralSight):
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
**1. Transient :**Created each time when requested.
Not required to be thread -safe, potentially less efficient (memory need to allocated for each instance and therfore it gives additional work to garbage collector)
**ex : services.AddTransient<School>();**

**2. Singleton :**Created once for the lifetime of the application
 The same instance will be reused and injected into all dependent classes. If the service is required frequently, such as per request, then this can have an improvement on application performance by avoiding regularly allocating new objects, which then require garbage collection only moments later.
Additionally, if the object is expensive to construct, limiting this to a single instantiation can improve your application performance versus registering the service as transient
Singletons are very well suited to functional style services where the methods take an input and return an output, and no shared state is used
When registering services as singletons, consider the implications of a single instance remaining allocated for the lifetime of the application. It's possible to create memory lakes if large amounts of memory are held by a service given that this will never be released for garbage collection. If a service with high memory requirements is used very infrequently, the singleton lifetime may not be the most appropriate choice of lifetime

allocates less objects,reduces load on GC
must be thread safe
Consider frequency of use vs memory consumption

ex : services.AddTransient<School>();

**3. Scoped :** Created once per request
example in one request if IEmployee is called by two or more classes then only one employee object will be created.
in the second request if IEmployee is called by two ore classes then only one employee object will be created.

**ex : services.AddScoped<School>();**

Safe Dependencies:
* a service should not depend on a service with a lifetime shorter than its own 
ex singleton service depends on Transient service (disadvantages: 1. transient service is captured by singleton service throughout its life,unnecessary reference.Objects living longer than their expected lifetime. 
 2. Accidental sharing of non-thread safe services between threads.

safe dependencies are:
Transient - > Transient,Scoped,Singleton
Scoped -> Scoped,Singleton
Singleton ->Singleton

Scope validation has been introduced in ASP.NET Core 2.0, which is enabled by default in development, validates container scopes at startup

**Service descriptors ** contain information about registered services.
Most complex service registration is done by service descriptors.
ex: var serviceDescriptor1=new ServiceDescriptor(typeof(IEmployee),typeof(Employee),ServiceLifeTime.Singleton);
ex: var serviceDescriptor2=new ServiceDescriptor.Describe(typeof(IEmployee),typeof(Employee),ServiceLifeTime.Singleton);
ex: var serviceDescriptor3=new ServiceDescriptor.Singleton(typeof(IEmployee),typeof(Employee));
ex: var serviceDescriptor4=new ServiceDescriptor.Singleton<IEmployee,Employee>();
services.Add(serviceDescriptor1);

var service=new ServiceDescriptor.Singleton<IEmployee,Employee>();

TryAdd will resolve first registered service.therefore order plays imp role.
services.TryAddSingleton<IEmployee,Employee>();

Replace Registration service:
services.Replace(SerivceDescriptor.Singleton<IWeatherForecaster,AmazingWeatherForecaster>()); // remove the first
services.RemoveAll<IEmployee>();

can register multiple implementation for interfaces:
ex : services.AddSingleton<IGeneralInterface,School>();
     services.AddSingleton<IGeneralInterface,Employee>();
     services.AddSingleton<IGeneralInterface,ClassRooms>();
     services.AddScoped<IGeneralInterface,Teachers>();
DI will give IEnumerable<IGneralInterface>();

There could be a chance of implementing adding same services 
ex: services.AddSingleton<IGeneralInterface,School>();
services.AddSingleton<IGeneralInterface,School>();
 which wil return IEnumerable<IGeneralInterface>()
better to use 
services.TryAddEnumerable(new[],{
serviceDescriptor.Singleton<ICourtBookingRule,ClubIsOpenRule>(),
serviceDescriptor.Singleton<ICourtBookingRule,ClubIsOpenRule>(),
serviceDescriptor.Scoped<ICourtBookingRule,class1>(),
serviceDescriptor.Scoped<ICourtBookingRule,class2>(),
});

**Adding a registration using an implementation factory** :  TO DO
**Registering an implementation**

services.TryAddSingleton<GreetingService>(); //will be availabe as a part of servicecollectoins.
services.TryAddSingleton<IHomePageGreetingService>(sp=>sp.GetRequiredService<GreetingService>());
services.TryAddSingleton<IGreetingService>(sp=>sp.GetRequiredService<GreetingService>());

the above registered services will point to the single object of GreetingService.

**Registering open generic services**
ex: public interface ILogger<out TCategoryName>:ILogger{}

public interface IDistributedCashe<T>
{
Task<T> GetAsync(string key);
Task RemoveAsyn(string key);
Task SetAsyn(string key,T item, int minutesToCache);
Task <(bool found, T value)> TryGetValueAsync(string key);
}
services.TryAddSingleton(typeof(IDistributedCache<>),typeof(DistributedCache<>));

**Clean code using Extension Methods:**

public static IServiceCollection addAppGreetingConfiguration(this IServiceCollection,IConfigiguration config){
services.Configure<FeatureConfiguration>(config.GetSection("Features"));
services.Configure<GreetingConfiguration>(config.GetSection("Features"));
services.Configure<Greeting2Configuration>(config.GetSection("Features"));
services.TryAddSingleton<GreetingService>(); //will be availabe as a part of servicecollectoins.
services.TryAddSingleton<IHomePageGreetingService>(sp=>sp.GetRequiredService<GreetingService>());
services.TryAddSingleton<IGreetingService>(sp=>sp.GetRequiredService<GreetingService>());

return services;
}

startup.cs:
public void ConfigureServices(IServiceCollectoin services){
services.addAppGreetingConfiguration(Configuration)
.addBookingServices()
.AddBookingRules();
}

### Injecting and resolving dependencies
1. constructor injection : rules
  assign default values for arguments not provided by the container.
  when services are resolved, a public constructor is required
  only a single applicable constructor can exist for services resolved via ActivatorUitilities (framework components such as controllers)

2. Action injection : when an object is required only at one method , then dont inject at constructor level. as there will be overhead of instantiating object.
public void actionDependencyInjection([FromServices]ICountry Country){

}
3. middleware injection : 
Constructor : runs once for the lifetime of the application, supports only singleton services, scoped or transient services will be captured and may not behave correctly.
Invoke/InvokeAsync: runs once per request, Services are resolved from the request scope, supports all service lifetime

4. view injection
index.cshtml
@inject IFeatureConfiguration Features
@if(Features.EnableWeatherForecast){
<div class="row">
 <div class="alert alert-info" role="alert">
  <h4> How's the weather?</h4>
  <p>@Model.WeatherDescription</p>
</div>
</div>
}












