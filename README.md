# Raygret
> Raygret is a raytracing renderer made with the [ray tracing in a weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html) guide.

it has some extra features compared to [ray tracing a weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html) it adds other features like settings and a more organize file structure and faster functions.

## Requirements
1. A cpp compiler.
2. an image viewer to open the ppm files it returns the renderer.
3. Git(optional), for downloading raygret.

## How to install

1. Clone the repo
```
git clone https://github.com/Franco-Senes/RayGret.git
```
2. Cd into the repo
```
cd Raygret
```

## Build the project
you can use any cpp compiler but will be using the **GCC** compiler:
### Create a build folder
```
mkdir -p build
```
### Build the image
```
g++ -std=c++17 index.cpp -o build/RayGret && \ build/RayGret > image.ppm
```

The image will be saved as **image.ppm**.

### Open the image
```
open image.ppm
```

## Settings
Settings like quality and camera positions and etc can be modify in the **settings.json** file.
```
{
  "samples_per_pixel": 1, # number of samples per each pixel
  "max_depth": 5, # maximum number of rays bouncing
  "aspect_ratio": 1.0, # aspect ratio of the image
  "image_width": 100, # image width how long is the image
  "cam": {
    "aspect_ratio": 1.7777777777777777, 
    "image_width": 400, 
    "samples_per_pixel": 10, 
    "max_depth": 5,
    "vfov": 20, # fov 
    "lookfrom": [13, 2, 3], # cam pos
    "lookat": [0, 0, 0], # where the camera looks at
    "vup": [0, 1, 0], # camera up directionn
    "defocus_angle": 0.6, # depth of field of the blur angle
    "focus_dist": 10.0 # focus distance
  }
}
```

made by [senes.dev](senes.dev).
