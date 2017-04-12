# Open CL Configuration

First and foremost it is important to notice that one machine can contain from an OpenCL perspective 

 - more than one platform
 - within each platform, more than 1 device
 - In some circumstances some machine can have different platforms as a consequence of multiple OpenCL drivers (example here under).

## Getting Number of Platform

```
//get number of platforms aka potential # of cards like CPU /GPU
	clGetPlatformIDs(0, NULL, &platformCount);
```
## Getting Number of device for a particular platform

```
//get number of devices contained in platform[i]
clGetDeviceIDs(platforms[i], CL_DEVICE_TYPE_ALL, 0, NULL, &num_devices);
```

## Examples

### [Classic] One Platform with 2 devices : 1 CPU/1GPU

```
CL_PLATFORM_VENDOR  |  [0] Apple
Device[0] Intel(R) Core(TM) i5-5257U CPU @ 2.70GHz supports OpenCL 1.2 
 1.1 Hardware version: OpenCL 1.2 
 1.2 Software version: 1.1
 1.3 OpenCL C version: OpenCL C 1.2 
 1.4 Parallel compute units: 4
CL_DEVICE_TYPE_CPU
Device[1] Intel(R) Iris(TM) Graphics 6100 supports OpenCL 1.2 
 2.1 Hardware version: OpenCL 1.2 
 2.2 Software version: 1.2(Sep 25 2016 23:45:03)
 2.3 OpenCL C version: OpenCL C 1.2 
 2.4 Parallel compute units: 48
CL_DEVICE_TYPE_GPU
```

### One Platform with 3 devices : 1CPU/2GPUs

```
CL_PLATFORM_VENDOR  |  [0] Apple
Device[0] Intel(R) Core(TM) i7-6700HQ CPU @ 2.60GHz supports OpenCL 1.2 
 1.1 Hardware version: OpenCL 1.2 
 1.2 Software version: 1.1
 1.3 OpenCL C version: OpenCL C 1.2 
 1.4 Parallel compute units: 8
CL_DEVICE_TYPE_CPU
Device[1] Intel(R) HD Graphics 530 supports OpenCL 1.2 
 2.1 Hardware version: OpenCL 1.2 
 2.2 Software version: 1.2(Mar 16 2017 22:07:32)
 2.3 OpenCL C version: OpenCL C 1.2 
 2.4 Parallel compute units: 24
CL_DEVICE_TYPE_GPU
Device[2] AMD Radeon Pro 460 Compute Engine supports OpenCL 1.2 
 3.1 Hardware version: OpenCL 1.2 
 3.2 Software version: 1.2 (Mar 16 2017 18:19:56)
 3.3 OpenCL C version: OpenCL C 1.2 
 3.4 Parallel compute units: 16
CL_DEVICE_TYPE_GPU
```

### Two Platforms with 2 different OpenCL version

```
CL_PLATFORM_VENDOR  |  [0] Advanced Micro Devices, Inc.
Device[0] Ellesmere supports OpenCL 1.2 AMD-APP (2264.10)
 1.1 Hardware version: OpenCL 1.2 AMD-APP (2264.10)
 1.2 Software version: 2264.10
 1.3 OpenCL C version: OpenCL C 1.2 
 1.4 Parallel compute units: 36
CL_DEVICE_TYPE_GPU
Device[1] Intel(R) Core(TM) i7-6700 CPU @ 3.40GHz supports OpenCL 1.2 AMD-APP (2264.10)
 2.1 Hardware version: OpenCL 1.2 AMD-APP (2264.10)
 2.2 Software version: 2264.10 (sse2,avx)
 2.3 OpenCL C version: OpenCL C 1.2 
 2.4 Parallel compute units: 8
CL_DEVICE_TYPE_CPU
CL_PLATFORM_VENDOR  |  [1] Intel(R) Corporation
Device[0] Intel(R) Core(TM) i7-6700 CPU @ 3.40GHz supports OpenCL 2.0 (Build 25)
 1.1 Hardware version: OpenCL 2.0 (Build 25)
 1.2 Software version: 1.2.0.25
 1.3 OpenCL C version: OpenCL C 2.0 
 1.4 Parallel compute units: 8
CL_DEVICE_TYPE_CPU
```


