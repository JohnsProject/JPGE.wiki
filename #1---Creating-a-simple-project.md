# Creating a simple project
In this tutorial you will learn how to create a window and show a 3D cube inside of it.

First of all you need to add the `.jar` file of the engine to your project. It is located at ` /target/JPGE.jar` in the repository.

 If you are using eclipse:

 `right click you project > Properties > Java Build Path > Libraries > Add external jars`

If not just search how add external libraries to your project on the web.

Now that you have the `.jar` file in your project we are ready to go.

So let's begin creating a new class called `SimpleCube`. Then, in the contructor add the following code to create a window:

``` Java
Engine.getInstance().setSceneWindow(new SceneWindow(320, 240));
```
Now let's create a 3D cube:
``` Java
Transform transform = new Transform(new int[3], new int[3], new int[] {1,1,1});
Mesh mesh = null;
try {
	mesh = SOMImporter.load(getClass().getResourceAsStream("/cube.som")); // load mesh from resources
} catch (ImportExeption e) {
	e.printStackTrace();
}
SceneObject cube = new SceneObject("Cube", mesh, transform);
```

And now we have this:

``` Java
public class SimpleCube {
	
	public static void main(String[] args) {
		new SimpleCube();
	}

	public SimpleCube() {
		Engine.getInstance().setSceneWindow(new SceneWindow(320, 240));
	}
}
```
