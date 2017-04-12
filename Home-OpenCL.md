OpenCL is ironically the opened platform that once was developed by Apple Inc. and then given to the community. The irony is that the aficionados of Apple are now waiting desperately for upgrading apple computer to OpenCL 2.0 which does not seem Apple's priority anymore.

Even though I grow as an anti apple for 30 years, I have been converted in 2011 as a apple supporter, since linux is clearly the underneath OS, I have enjoyed ever since not only the quality of Linux as well as the ultimate client experience that Apple brings to even developper.

it is worth noticing that Apple has done a pretty good job at packaging linux, despite the fact that people pretend it is only 99.9 linux. Having ubuntu 16.04 I must admit that compatibility issue are not frequent or easy to overcome.

Let's be honest CUDA is way ahead of OpenCL, however history has proven that quality does not always triumph, in the case I prefer openness than proprietary. Furthermore benchmark do prove that OpenCL is achieving already great result.

***

**Long story short : I have decided to explore OpenCL instead of CUDA.**

# GPU is a reality everywhere today.

when I started to explore the potential of GPUs, my first question was : "why can't I use my basic graphic card on my macbook pro to prove  the point that GPU has computing power that can significantly outperform CPU for particular  computation”. Ok, you will tell me, I did not want to do any test, engineers have achieved that already thus the graphic card!!! Anyway, I am like a kid, I like to do it by myself and try it by myself and admire what technology can produce.

My basic use case to get my feet wet was to **measure** how much operations should I apply to a vector of scalar to get the benefit of the GPU (this is the goal of [SimpleOpenCL](https://github.com/bigleuxenchef/GPU/tree/master/SimpleOpenCL). Then I face my first few challenges:

* How to measure the benefit
* what to compare ?

__first and foremost how can I make my first GPU program?__

### ✌️ Note :
Ironically I have not found a program that can read the configuration of a current machine holistically. I needed several try and error to tune it. First I thought I was not understanding the basics, finally I fix the code my way.

# GPU ‘Hello World’

### Reusing and adapting what many have done before you

Surprisingly, I was very surprised when taking program as is that people did not really made a very comprehensive and portable ‘Hello world’ program.
I started to have many errors that for an experienced C programmer that I thought I was were not necessarily difficult to understand, however to fix them I needed to go back to basics and learn a bit more about GPU architecture to help me fixing them in understanding the fix I am doing rather than try and error.

This is at that very moment I started to discover the true power of OpenCL (or CUDA):

* The power of C (ok for the millenial it sounds old school)  with the flexibility of the just in time compilation
* Portability across platform, across OS. 
* OpenCL is agnostic of whether you run on GPU or CPU.
 

### Understanding what is installed on your machine

[StatusOpenCL](https://github.com/bigleuxenchef/GPU/tree/master/Status%20Open%20CL)

### How to Measure performance

This big question will be treated in a different [room](https://github.com/bigleuxenchef/Profiling-Code)

See below the three cases hat illustrates 

# Alleluia

## The Case #1 : demonstrating performance of GPU vs. CPU 👍 

Take a vector of 512,000,000 float and apply to each element the following transformation :

Assuming input[i] is the i<sup>th</sup> element of vector input.
Assuming output[i] is the i<sup>th</sup> element of vector output.

The kernel will apply the three operations to the input and return the output.

```
output[i] = input[i] * input[i];
output[i] = sqrt(output[i]);
output[i] = log[output[i]);
```

#### Remark

I play around with many features of OpenCL, ultimately I just took 3 simple instructions to see how much needs to be consider to offset the overhead (creating kernel, memory management in-out).


### OpenCL on GPU results

```
GPU device name : Intel(R) Iris(TM) Graphics 6100 
Parallel compute units: 48
workgroup size 256
Number of Batch 4 - Batch Size 128000000 - steps 512000000
 0.00002	seconds to allocate memory
 2.36028	seconds to initialize memory
 0.00682	seconds to find devices
 0.01188	seconds to create context
 0.00526	seconds to create command queue
 0.00001	seconds to find create program
 0.00080	seconds to build program
 0.00006	seconds to construct kernel
 2.12697	seconds to populate input queues
 0.22442	seconds to execute program
 0.53503	seconds to read output queues
 0.00000	seconds to test results sequentially
===================================================
 5.36207	total seconds to run
Elapsed time: 8.67741.
bye ...
```

### OpenCL on CPU results

```
CPU device name : Intel(R) Core(TM) i5-5257U CPU @ 2.70GHz 
Parallel compute units: 4
workgroup size 128
Number of Batch 4 - Batch Size 128000000 - steps 512000000
 0.00003	seconds to allocate memory
 2.49527	seconds to initialize memory
 0.00201	seconds to find devices
 0.00005	seconds to create context
 0.00001	seconds to create command queue
 0.00001	seconds to find create program
 0.00127	seconds to build program
 0.00023	seconds to construct kernel
 6.78042	seconds to populate input queues
 4.35412	seconds to execute program
 2.40415	seconds to read output queues
 0.00000	seconds to test results sequentially
===================================================
16.12326	total seconds to run
Elapsed time: 11.0872.
bye ...
```

## The Case #2 : demonstrating portability 👍 

Case #1 has achieved portability of code on GPU/CPU
However I wanted to stress the portability on different Operating System and different HW.
I am lucky enough to have a Lenovo P310 (i7) with AMD RX480 with ubuntu 16.04. **This is when I went back to basic and to review the architecture of OpenCL/GPU** :-1:.The program in Case #1 was built on OSX with everything that seemed standard on Eclipse (I did started first using XCode but I found it weird to use a portable technology like OpenCL on a proprietary environment like XCode). Indeed my code that ran very well on OSX could not run anymore on my other platform, initially I took the skeleton code from internet and it works pretty well, I mainly added logging measurement and change the kernel. I started to realized that the setup of OpenCL was almost working by accident, I did not pay attention but the person who built the code missed few things to make the program truly working.

### Back to Basic :[StatusOpenCL](https://github.com/bigleuxenchef/GPU/tree/master/Status%20Open%20CL)
I need to go back to my basic program to read what the status of my envirnment was this is why I play around and build my own version of the status of my OpenCL platoform

#### Lenovo P310 with Rx480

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

#### MacBook Pro 13"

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
#### MacBook Pro 15"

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
## The Case #3 : Kernel built just in time

[myhellocl](https://github.com/bigleuxenchef/GPU/tree/OSX/myhellocl)