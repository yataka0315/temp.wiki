# Summary
We have a system to host many AI models. The server with a limited capacity caches the instance of the AI models so that we can reuse them, as loading new instance of the model is costly.

## The server
The [Server](#Server-class) class is the only one interface faced to the user. Models are dynamically loaded and unloaded transparently by the Server. 
This class manages model instance generation and destruction.

When its instance() method is called, the server does:
1. Load or reuse the model  <br>
 -> If the model exists in cache => reuse that instance <br>
 -> If model is not loaded: <br>
   --> If the number of instances exceeds the capacity, the server deletes an instance from the cache <br>
     --->Here, the server must delete the least recently used one. <br>
   --> Creates a new instance of the Model class and cache it <br>
3. Call Model::inference() of the instance


# Classes
## Model class
### Methods
- public constructor(id: int)
- public inference(): void
- public getId (): int

#### public Model::constructor(id: int)
Create a Model instance with given ID

#### public Model::inference() : void
This method does nothing. Just reserved.

#### public Model::getId() : int
Gets the model ID


## Server class
### Methods
+ constructor(maxInstanceCount: int)
+ public inference(modelId: int) : void
+ public getLoadedModelIds() : int[]

#### Server::constructor(maxInstanceCount: int)
	Creates a Server instance with given capacity (maxInstanceCount)

#### Server::inference(int: modelId) : void
	Calls inference() method of the model instance with given ID.
	If the model is not instantiated, the server creates an instance of the Model with the given ID.
	Once the model is loaded, the server retains the instance in some internal cache so that the instnace can be reused.
	When creating a new instance, if the capacity is full, the server release the instance of which is the least recently used model.
	Here, "used" means tow events; "instantiated" or "inference() method is called".

#### Server::getLoadedModelIds(): int[]
	Returns an array of model instances which are cached inside.
	Each element of the array is the model ID.
	This array must be orderd by the last-used time. For example, the first element of the array must be the least recently used one, and the last must be the most recently used one.


# Sample usage code (C#)
```csharp
static void Main()
{
	var capacity = 3;
	var input = new int[] { 1, 2, 3, 4, 5, 6, 7, 8 ,9 } 

	// Create a server instance with given capacity
	var server = new Server(capacity);

	// Request inference with the given modelIds and its order
	foreach ( var modelId in input )
	{
		server.Inference(modelId);	
	}

	// Check the cache state
	var loadedModelIds = server.GetLoadedModelIds();
	System.Console.WriteLine(string.Join(",", loadedModelIds)); // => 7,8,9
}
```
