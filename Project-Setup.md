The context acts as the root of the dependency injection container, it is responsible for creating the container and binding installers to it.  

1. Add a node to your scene and attach the `Context.cs` script to it.
2. Set your desired settings for your scene context in the inspector.
3. Create an installer and add it to the context - see [Installers](installers) for more information.

There should never be more than one context in a scene.