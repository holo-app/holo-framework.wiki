# Vector3

The `Vector3` class creates a shared convention for a three-dimensional vector (X, Y, and Z) in the Holo framework. In practice, the Holo framework Vector3 will typically be converted to an engine-specific implementation.

# Vector2

The `Vector2` class creates a shared convention for a two-dimensional vector (X and Y) in the Holo framework. In practice, the Holo framework Vector2 will typically be converted to an engine-specific implementation.


# Large World Coordinates

The Holo framework establishes the convention of supporting Large World Coordinates through the use of 64 bit numbers in its Vector classes. In other words, we use `double` instead of `float`. This enables the Holo platform to support much larger worlds, such as an entire solar system. The support for large world coordinates varies by game engine. Unreal Engine and Godot both have support for 64 bit coordinate systems, while Unity does not. Regardless, we would like to be forward thinking in the Holo framework, and let the client/server implementation decide how (or if) they will implement this functionality.