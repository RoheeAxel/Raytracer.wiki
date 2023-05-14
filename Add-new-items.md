It is possible to add materials, primitives or lights in the raytracer.

# Materials
The plugin you are going to create must be added as a .so in the plugins/materials folder.
To create a Material you need to implement interface **IMaterial**.
```CPP
#include <IMaterial.hpp>

class MySuperMaterial : public IMaterial {
```

To also need to add an entrypoint. Your entrypoint must take as a parameter an std::string containing all the options for the instantiation of your class.
```CPP
extern "C" MySuperMaterial *create(const std::string &options) {
    return new MySuperMaterial(options);
}
```

To call your material in the config file, use the name given to the .so

# Shapes
The plugin you are going to create must be added as a .so in the plugins/shapes folder.
To create a Material you need to implement abstract class **AShape**.
```CPP
#include <AShape.hpp>

class MySuperShape : public AShape {
```

To also need to add an entrypoint. Your entrypoint must take as a parameter an std::string containing all the options for the instantiation of your class.
```CPP
extern "C" MySuperShape *create(const std::string &options) {
    return new MySuperShape(options);
}
```

To call your shape in the config file, use the name given to the .so

# Lights
The plugin you are going to create must be added as a .so in the plugins/lights folder.
To create a Material you need to implement abstract class **ILight**.
```CPP
#include <ILight.hpp>

class MySuperLight : public ILight {
```

To also need to add an entrypoint. Your entrypoint must take as a parameter an std::string containing all the options for the instantiation of your class.
```CPP
extern "C" MySuperLight *create(const std::string &options) {
    return new MySuperLight(options);
}
```

To call your shape in the config file, use the name given to the .so