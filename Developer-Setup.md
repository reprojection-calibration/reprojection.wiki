## TLDR;

I developed all C++ code using CLion's [Docker toolchain](https://www.jetbrains.com/help/clion/clion-toolchains-in-docker.html).

## Setup

Build the development image for the core C++ library run `./building/local/build_image.sh`.

### Toolchain

Follow the CLion [Docker toolchain](https://www.jetbrains.com/help/clion/clion-toolchains-in-docker.html) instructions. 

* Once the image is built, in the "Image" drop-down select `reprojection:development`. 
* In "Container Settings" enter `-e DISPLAY=:0.0 --entrypoint= -v /tmp/.X11-unix:/tmp/.X11-unix -v /dev:/dev --privileged --rm`, the mounted volumes and `DISPLAY` setting enable the toolchain to open graphical displays (adopted from [this Medium article](https://medium.com/@steffen.stautmeister/how-to-build-and-run-opencv-and-pytorch-c-with-cuda-support-in-docker-in-clion-6f485155deb8)).

That should be all you need to do. The "CMake" and "Debugger" fields should autofill and display little green check marks after selecting the development image. 

### Project Root

In the CLion file explorer navigate to `code/library/` and right click on the `CMakeLists.txt`. Select "Load CMake Project". It should load and create a folder `cmake-build-debug` in the `code/library/` folder. This build folder will not be used by the Docker toolchain setup in the next step, and can be deleted.

### CMake Profile

In the "CMake" menu add a profile or edit the default one. 

* Set "Toolchain" to the name of the toolchain you just created in the previous step.
* Set "CMake options" to `-DBUILD_TESTING=ON`

If you confirm your action and look in `code/library/` you should now see a folder like `cmake-build-debug-docker-reprojection`. 

> [!IMPORTANT]
> Select "Release" for the "Build type" by default. It is the fastest profile but does not include debug symbols. If you are using the debugger set the build type to "Debug".

