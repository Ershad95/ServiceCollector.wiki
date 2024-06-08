# **BaseGenerator**Class:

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