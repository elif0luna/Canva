# Supporting GPU-accelerated ML

[Original PDF](Supporting_GPU-accelerated_ML.pdf)

1. Supporting GPU-accelerated Machine Learning with Kubernetes and Nix

In the middle of 2021, the ML Platform team rebuilt the container base images we use in our cloud GPU stack FROM scratch, using Nix. Nix is many things: a functional package manager, an operating system (NixOS), and even a language. At Canva we widely employ the Nix package management tooling, and for this image rebuilding work Nix's dockerTools.buildImage function was crucial.

🦩 Cloud GPU sandwich:

1. A host operating system (OS) running in a VM as a Kubernetes node.

2. The container runtime — including extensions for GPU interoperability.

3. A GPU device 'mapper' (not pictured) — allows individual containers to connect, via an NVIDIA device driver, to the underlying GPU peripheral hardware.

4. The Nix 'base' container image, built using Nix's dockerTools and containing only the essential system files required to run our GPU-accelerated Python applications.

5. An application container image, bundling in the GPU-enabled Python framework (PyTorch or Tensorflow) and Python application code. This is layered on our Nix 'base' image, adding only application source code and third-party Python package files such as PyTorch or Tensorflow.

The host OS for the GPU-supporting AMI is Amazon Linux 2 (Amazon Linux 2018.03), just like the standard EKS AMI, but layered in are NVIDIA drivers and a container runtime. So the AMI contains the first few layered components in our

![Page 2 preview](image.png)

GPU stack.

Under /lib64, we find a bunch of CUDA or NVIDIA shared object library files, including libcuda.so of course. libcuda.so is a symlink to the versioned driver library file. The NVIDIA container runtime is a direct dependency of the NVIDIA Container Toolkit. It provides "a container runtime library and utilities to automatically configure containers to leverage NVIDIA GPUs." That library is "a simple CLI utility to automatically configure GNU/Linux containers leveraging NVIDIA hardware."

The nvidia-container-runtime itself claims to be a "modified version of runC adding a custom pre-start hook to all containers". This allows us to run containers that need to interact with GPUs.

🦩 Within K8s, the NVIDIA/k8s-device-plugin does this. It is responsible

for mapping particular devices into the container's filesystem at /dev/. It does not mount the NVIDIA driver library files. Remember, that is handled beforehand by the NVIDIA container runtime. The k8s-device-plugin is a K8s Daemonset, which means at least one plugin server is run on each cluster node, cooperating with the node's kubelet. The plugin's responsibility is to register the node's GPU resources with the kubelet (which manages the running of containers in a pod on a single node), keep track of GPU health, and importantly for us, help the kubelet respond to GPU resource requests included in the container specs. When a node's kubelet receives a request like this, it looks for the matching device plugin — in this case k8s-device-plugin — and initiates an 'allocation phase' within which the device plugin sets up the container with the GPU devices, mapping them into /dev/ in the container's filesystem. On container stop, a 'prestop' hook is called where the device plugin is responsible for unloading the drivers and resetting the devices, ready for the next container.

Nix docker tools: Our Nix-built 'base images' use the aforementioned

dockerTools functions provided by Nixpkgs, a collection of over 80,000 software

packages that you can install with the Nix package manager. We attempt to copy into our base images only what's needed to run the Python ML applications targeting the platform. Jump into a shell on a running container and you won't find tools such as tar or wget. A base image must set: NVIDIA_DRIVER_CAPABILITIES=compute,utility in its environment because the NVIDIA container runtime library looks at this to determine which libraries to mount inside a new container; it's a crucial environment variable.

The end result of our debugging and patching is that required library files sitting on our K8s node hosts are available within the container's filesystem and our engineer's GPU-accelerated application processes can find them at runtime.

At the application image. We have two things to layer in: first-party application code and third-party PyPi packages.
