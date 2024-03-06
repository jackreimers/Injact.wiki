## ❓ About Injact
TODO: Write introduction. 

## 🛠️ Project Setup
1. Add a node to your scene and attach the `Context.cs` script to it.
2. Set your desired settings for your scene context in the inspector.
3. Create an installer and add it to the context - see [Installers](Installers) for more information.

## 🧩 Context
The context acts as the root of the dependency injection container, it is responsible for creating the container and binding installers to it.  
There should never be more than one context in a scene.

## ⚙️ Settings 
`Search For Nodes`  
- If enabled, Injact will search for all nodes in the scene and attempt to inject into them.  
- Default: `true`

`Search For Installers`  
- If enabled, Injact will search for installers in the scene and add them to the context.
- Default: `false`

> **Note**  
> If you are using `Inject Into Nodes` or `Search For Installers` the container will need to search the entire scene tree which will not be performant on larger projects.  
> Consider manually setting nodes and installers if you are experiencing performance issues.

`Inject Targets`  
- A list of nodes to be injected into at startup.
- Leave empty if using `Search for Nodes`.

`Installers`  
- A list of the node installers to be used by the context, see [Installers](Installers) for more information.
- Leave empty if using `Search for Installers`.

`Log Debugging`
- If enabled, Injact will log debug messages to the console.
- Default: `true`

`Log Tracing`
- If enabled, Injact will log profiling messages to the console.
- Default: `true`
