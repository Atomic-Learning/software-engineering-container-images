A container image is a read-only blueprint used to create containers. It includes the application code, runtime, system tools, libraries, and settings required for the software to run. Using images is usually much faster than assembling a container environment from scratch each time, because much of the required setup is already packaged and reusable.

# Containers vs Images

If a container is a running instance, then an image is the packaged template it starts from. You can run multiple containers from the same image, and each one begins with the same baseline environment.

A running container adds a writable layer on top of the image, so changes made inside a container do not automatically update the original image.

# Base Images and Layers

Container images are built in layers, and one image can be built from another by adding new layers on top. This creates a chain of related images for different purposes. Compared with a collection of independent images, this is easier to maintain and update and, because unchanged layers are reused, rebuilding images and downloading updates is often much faster too.

# Image Registries

Images are usually stored in registries, which are services for publishing and sharing images. Common examples include Docker Hub, GitHub Container Registry, Microsoft Container Registry (MCR), and private organisational registries.

Registries make collaboration easier: teams can publish an image once, then pull the same image onto different machines for consistent results. Some registries contain public images that can be pulled by anyone.

# Image Naming Conventions

Image names are usually written in a format like `registry/path/image:tag`, such as `mcr.microsoft.com/devcontainers/python:1-3.11-bullseye`. The `tag` is optional and often indicates a version or variant. If no tag is provided, tools often use the default tag `latest`, so many teams prefer explicit tags to make behaviour more predictable.
