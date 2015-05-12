## Software and Tools

* ARM GNU Tool Chain ([link](https://launchpad.net/gcc-arm-embedded/4.8/4.8-2013-q4-major/%2Bdownload/gcc-arm-none-eabi-4_8-2013q4-20131204-win32.exe))
* FreeRTOS (latest version)
* Atmel Software Framework ([link](http://www.atmel.com/tools/AVRSOFTWAREFRAMEWORK.aspx))
* Python (Python 2.x required)
* SCons (latest version)

## Configuring the Project Environment
* Get TCL for Arduino Due
`git clone https://git.allseenalliance.org/gerrit/core/ajtcl.git`
* Set up environment variables
`Environment Variables
FREE_RTOS_DIR
ATMEL_DIR
ARM_TOOLCHAIN_DIR
C:\Python27; C:\Python27\Scripts`

## Configuring RTOS
* Navigate to the FreeRTOSConfig.h file, located in %ATMEL_DIR%/thirdparty/freertos-7.3.0/module_config.
* Update the configCPU_CLOCK_HZ macro: Replace the sysclk_get_cpu_hz() function with 84000000UL.
* Add the following macros:

> define vPortSVCHandler SVC_Handler
> define xPortPendSVHandler PendSV_Handler
> define xPortSysTickHandler SysTick_Handler

##Building with SCons
* Build: scons TARG=bsp AJWSL=due VARIANT=debug WS=off
* clean object: scons TARG=bsp AJWSL=due VARIANT=debug WS=off -c

##Flash into chip
* Connect J-link to Arduino board via debug port
* Open J-Arm -> select chip(AT91SAM3X8E)
* Chose connection type: SWD
* Finialy flash hex file to board
