This page specifies all the parameters necessary for the lights

# Ambient light
```
ambient = (
        {
            color = {r = 255; g = 255; b = 255};
            intensity = 0.1;
        }
)
```
- **color**: light color
- **intensity**: light intensity

# Directional Light
```
directional = (
        {
            color = {r = 255; g = 255; b = 255};
            intensity = 1;
            direction = {x = 1.0; y = 0.0; z = 0.0};
        }
)
```
- **color**: light color
- **intensity**: light intensity
- **direction**: light direction

# Point light
```
point = (
        {
            color = {r = 255; g = 255; b = 255};
            intensity = 1;
            position = {x = -2.0; y = 2.0; z = -1.0};
            direction = {x = 0.0; y = -1.0; z = 0.0};
        }
)
```
- **color**: light color
- **intensity**: light intensity
- **position**: light position
- **direction**: light direction
