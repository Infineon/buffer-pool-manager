# Buffer pool manager middleware Library

## Overview
Buffer pool manager middleware library provides APIs to create pool of fixed size buffers, receive the available buffer and free it back to the pool after the use.

## Features
* Supports registration of callback to notify whenever buffer is available to use.
* Supports pool of fixed size buffer.
* Supports API to get the statistics (buffers available, buffers in use) of buffer pool.

## Supported platforms
* PSoC&trade; Edge E84 MCU

## Dependencies

## Quick start

1. To use the buffer pool manager middleware library, include the below dependent libraries
     - [freertos](https://github.com/infineon/freertos)
     - [connectivity-utilities](https://github.com/infineon/connectivity-utilities)

2. Define the following COMPONENTS in the application's Makefile to build the application using this library:
     ```
      COMPONENTS=FREERTOS
     ```

3. This library disables all the debug log messages by default. To enable the library log messages, application must perform the following:
  - Add `ENABLE_BUFFER_POOL_LOGS` macro to the *DEFINES* in the application's Makefile. The following is the Makefile entry example:
     ```
       DEFINES+=ENABLE_BUFFER_POOL_LOGS
     ```
  - Call the `cy_log_init()` function provided by the *cy-log* module. cy-log is part of the *connectivity-utilities* library. See [connectivity-utilities library API documentation](https://Infineon.github.io/connectivity-utilities/api_reference_manual/html/group__logging__utils.html) for cy-log details.


### Additional information
* [Buffer pool manager RELEASE.md](./RELEASE.md)
* [Connectivity utilities API documentation - for cy-log details](https://Infineon.github.io/connectivity-utilities/api_reference_manual/html/group__logging__utils.html)
* [ModusToolbox&trade; Software Environment, Quick Start Guide, Documentation, and Videos](https://www.infineon.com/cms/en/design-support/tools/sdk/modustoolbox-software/)
* [Buffer pool manager library version](./version.txt)