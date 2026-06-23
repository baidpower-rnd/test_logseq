## FPU
	- Floating Point Unit
		- used to do floating point op in mcu
	- In stm this is by default **turned on**
		- To turn it off:
			- Properties->C/C++ Build->Settings->Tool Settings->MCU/MPU Settings
				- Floating Point Unit: None
				- Floating point ABI: Software Implementation
- ## Downloading Prog onto MCU
	- Launch Config:
		- Debug:
			- Debug Probe: ST-LINK (GDB)
			- Interface: SWD
			- Serial Wire Viewer: Enabled
-
- # Data Logging
	- ### SWO -> Serial Wire Output
		- {{renderer :drawio, 1781856037985.svg}}
		- SWD: Serial Wire Debug-> 2 wire protocol to read the register content of ARM CPU
			- This is a Physical hardware with two lines
				- [[SWDIO]]: Bidirectional Data
				- [[SWCLK]]: Clock driven by host (ST-Link)
			- This is an alternative to [[JTAG]]
				- Can Program internal [[flash]]
				- Access memory registors
				- Can add break points, stop/run CPU
			- {{renderer :drawio, 1781857451314.svg}}
			- ITM is used to have printf() style debugging in ARm Cortex M processor
				- To catch the debug signals from IRT, we must have ITR support in IDE (Cube IDE has it). and we have to modify the `_write()` method of [[libc]]. `printf()` uses `_write()` as low level API.
					- In place of: `__io_putchar(*ptr++);`
					- Replace with: `ITM_SendChar(*ptr++);`
						- Implementation of the function
						  ```c
						  /////////////////////////////////////////////////////////////////////////////////////////////////////////
						  //					Implementation of printf like feature using ARM Cortex M3/M4/ ITM functionality
						  //					This function will not work for ARM Cortex M0/M0+
						  /////////////////////////////////////////////////////////////////////////////////////////////////////////
						  //Debug Exception and Monitor Control Register base address
						  #define DEMCR        			*((volatile uint32_t*) 0xE000EDFCU )
						  /* ITM register addresses */
						  #define ITM_STIMULUS_PORT0   	*((volatile uint32_t*) 0xE0000000 )
						  #define ITM_TRACE_EN          	*((volatile uint32_t*) 0xE0000E00 )
						  void ITM_SendChar(uint8_t ch) {
						  	DEMCR |= ( 1 << 24);	//Enable TRCENA
						  	ITM_TRACE_EN |= ( 1 << 0);	//enable stimulus port 0
						  	while(!(ITM_STIMULUS_PORT0 & 1));	// read FIFO status in bit [0]:
						  	ITM_STIMULUS_PORT0 = ch;	//Write to ITM stimulus port0
						  }
						  ```
				- In **Debug Configuration**
					- **Serial Wire Viewer(swv)** = Enabled
					- **Core Clock** = The HCLK of the core
					- **Max SWO CLK** < HCLK
				- Navigate to: `Window-> Show View-> SWV-> SWV Data Console`
				- Inside Console:
					- `Configure Trace-> ITM Stimulus Port-> Port 0`
					- `Start Trace`
					- `Resume` (In Debug pean)
	-
	- ### OpenOCD SemiHosting
	-
	- # Debugging
		- ### Debugging Options
			- Serial wire viewer & Data tracing (printf style debugging)
			- [[Single stepping]]
			- [[Breakpoints]]
			- [[Disassembly]]
			- [[Register window]]
			- [[Call Stack]]
			- [[Expression and Variable Window]]
			- [[Memory browser]]
			- [[Data watch point]]
			- [[Fault analyzer]]
			- [[SFR]]
		- ### Debug
			- `Run-> Debug As-> STM32 C/C++ Application`
			- IDE automatically halts processor execution at the very first instruction of main()
			-
-
- # Memory Map
	- [[mmap()]]
-
- # Bus Interfaces
	-