# Welcome to the ServiceRegistra wiki!

Features:

* Simple service registration
* Dependency injection of registered services
* .Net Standard 1.5 

## Registering services

You can register the service interface and the implementing class by calling the `Register` static method on the `ServiceRegistra` class

	using DSoft.ServiceRegistra
	
	ServiceRegistra.Register<IAService, AImplementation>();
	
You can register assemblies containing the service interfaces and implementations instead of manually registering each implementation using the `RegisterFromAssemblies` methods.


	using DSoft.ServiceRegistra
	
	//Register using a type for each assembly
	ServiceRegistra.RegisterFromAssemblies<IAService, AImplementation>();
	
	//Register using the assemblies directly
	ServiceRegistra.RegisterFromAssembliesA(isAssembly, imAssembly);
	


## Consuming services

To retrieve a service implementation use the `Service` static method on the `ServiceRegistra` class


	using DSoft.ServiceRegistra
	
	var serImp = ServiceRegistra.Service<IAService>();
	
	
## Dependency Injection

If your implementation class contains a constructor with parameters that are other service interfaces then `ServiceRegistra` will load and pass the corresponding implementation object through when instatiating the requested service implementation.

	using DSoft.ServiceRegistra
	
	public class AImplementationOne : IImplematationOne
	{
		public AImplementationOne(IImplematationTwo serviceTwo, IImplematationThree serviceThree)
	}
	
	...
	var serImp = ServiceRegistra.Service<IImplematationOne>();  //instantiated implementation of serviceTwo and serviceThree will be passed to AImplementationOne on activation
	

Note: A new instance is created each time and instatiated objects are not retained by `ServiceRegistra`
