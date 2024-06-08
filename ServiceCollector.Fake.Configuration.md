# **BaseGenerator** Class:

The BaseGenerator class provides a mechanism to create instances of objects with fake data using the **AutoFixture** library customized with **AutoNSubstitute**.

# FakeConfiguration<TService> Class:

The **FakeConfiguration<TService>** class is used to configure a fake service instance. 
This class is designed to help set up and customize the behavior of a fake service for testing and development purposes.

<pre>namespace ServiceCollector.Fake.Configuration
{
    public class FakeConfiguration<TService> where TService : class
    {
        public TService Service { get; }

        public FakeConfiguration(TService service)
        {
            Service = service;
        }
    }
}</pre>
**Description:**

The Service property holds the instance of the fake service being configured. This property allows access to the fake service so that its behavior can be customized as needed.

**Type**
TService: The type of the service being faked.

# **FakeConfigurationWithMultiEnvironment<TService>** Class : 

The **FakeConfigurationWithMultiEnvironment<TService>** class allows the configuration of fake services for multiple environments.

 This class provides a mechanism to set up different fake implementations of a service based on the target environment, facilitating testing and development across various stages (e.g., Development, Staging, Production).

<pre>
namespace ServiceCollector.Fake.Configuration
{
    public class FakeConfigurationWithMultiEnvironment<TService>
        where TService : class
    {
        private readonly string _currentEnv;
        public IDictionary<string, TService> Services { get; private set; }

        public FakeConfigurationWithMultiEnvironment(string currentEnv)
        {
            _currentEnv = currentEnv;
            Services = new Dictionary<string, TService>();
        }

        public void Add(string targetEnvironment, Action<TService> service)
        {
            var serviceObject = BaseGenerator.Create<TService>();
            service(serviceObject);
            Services.Add(targetEnvironment, serviceObject);
        }

        public void Add(Action<TService> service)
        {
            var serviceObject = BaseGenerator.Create<TService>();
            service(serviceObject);
            Services.Add(_currentEnv, serviceObject);
        }
    }
}
</pre>

# ServiceConfigExtension
The **ServiceConfigExtension** class provides extension methods for configuring fake services in your application using the IServiceConfig interface. 

These methods facilitate testing and development by allowing you to replace real service implementations with fake ones under specified environments.

### FakeInMultiEnvironments<TService> method : 

<pre>
public static IServiceConfig FakeInMultiEnvironments<TService>(
    this IServiceConfig serviceConfig,
    Action<FakeConfigurationWithMultiEnvironment<TService>> action,
    string currentEnvironment = "Development")
    where TService : class
</pre>

**Parameters**:

**serviceConfig**: The IServiceConfig instance to which the fake service will be added.

**action**: An action to configure the fake service for multiple environments.

**currentEnvironment**: The environment in which the application is currently running (default is "Development").

**Returns:**

IServiceConfig: The same IServiceConfig instance with the fake service configured for the specified environment.

<pre>
serviceConfig.FakeInMultiEnvironments<IMyService>(config =>
{
    config.Add("Development", service =>
    {
        service.DoSomething().Returns("Development Fake Result");
    });

    config.Add("Staging", service =>
    {
        service.DoSomething().Returns("Staging Fake Result");
    });

    config.Add("Production", service =>
    {
        service.DoSomething().Returns("Production Fake Result");
    });
});
</pre>
