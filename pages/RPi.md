# RPi [[GPIO]] Programming
- ### DigitalRead:
	- gpio_read.c
	  ```c
	  #include <stdio.h>
	  #include <stdint.h>
	  #include <fcntl.h>
	  #include <sys/mman.h>
	  #include <unistd.h>
	  
	  #define GPIO_BASE   0x7E200000
	  #define GPLEV0      0x34    // GPIO Pin Level register
	  
	  int main(void) {
	      int fd = open("/dev/gpiomem", O_RDWR | O_SYNC);
	      if (fd < 0) {
	          printf("Need to run as root! sudo ./yourprogram\n");
	          return 1;
	      }
	  
	      // Map 4 KB page that contains the GPIO registers
	      uint32_t *gpio = mmap(NULL, 4096, PROT_READ | PROT_WRITE, MAP_SHARED, fd, GPIO_BASE);
	      if (gpio == MAP_FAILED) {
	          printf("mmap failed!\n");
	          close(fd);
	          return 1;
	      }
	  
	      // Now gpio is a pointer to the start of GPIO registers
	      uint32_t *gplev0 = gpio + (GPLEV0 / 4);   // pointer arithmetic! divide by 4 because uint32_t
	      uint32_t levels = *gplev0;                // read all 32 GPIO pins at once
	  
	      printf("GPIO levels (pins 0–31): 0x%08X\n", levels);
	  
	      // Example: Is GPIO 17 high?
	      if (levels & (1u << 17)) {
	          printf("Pin 17 is HIGH\n");
	      } else {
	          printf("Pin 17 is LOW\n");
	      }
	  
	      munmap(gpio, 4096);
	      close(fd);
	      return 0;
	  }
	  ```
		- [[/dev/gpiomem]] is the actual physical memory block that is used for gpio operations
		- [[mmap()]] mapes the portion of physical memory in user space
			- comes from **sys/mman.h**
			- The file is opened in **O_SYNC** mode -> synchronous opening with hardware address -> must for hardware operations
			- First parameter of **mmap()** -> address in memory where the function can keep the mapped values. I have provided [[NULL]] as address pointer to let the system choose the address at its own.
			- Returns pointer to beginning of the GPIO block (0x7E200000)
		- GPLEV0(=34) is the offset of the register that indicates the level of GPIO0.
			- uint32_t occupies 4 bytes.
			- So the gpio pointer hove to advance just by 34/4=13 steps to reach the particular register.
		- [[munmap()]] removes the mapping
	- To compile `c99 -Wall -std=c2x -o gpio_read gpio_read.c -lm`
-
- ### Blink
	- blink.c
	  ```C
	  #include <stdio.h>
	  #include <stdint.h>
	  #include <unistd.h>
	  #include <fcntl.h>
	  #include <sys/mman.h>
	  
	  #define GPIO_BASE 0x7E200000
	  #define GPFSEL1 0x04
	  #define GPFSET0 0x1C
	  #define GPFCLR0 0x28
	  #define LED_PIN 17
	  
	  int main(int argc, char *argv[])
	  {
	    int fd = open("/dev/gpiomem", O_RDWR | O_SYNC);
	    if (fd < 0) {
	      printf("ERROR: Need to run with root priviledge\n");
	      return 1;
	    }
	  
	    uint32_t* gpio = mmap(NULL, 4096, PROT_READ | PROT_WRITE, MAP_SHARED, fd, GPIO_BASE);
	    if (gpio == MAP_FAILED) {
	      printf("Error: mmap() failed\n");
	      close(fd);
	      return 1;
	    }
	  
	    volatile uint32_t* data_dir_reg = gpio + (GPFSEL1 / 4);
	    volatile uint32_t* gp_set_reg = gpio + (GPFSET0 / 4);
	    volatile uint32_t* gp_clr_reg = gpio + (GPFCLR0 / 4);
	  
	    *data_dir_reg |= (1u << 21);
	  
	    while (1) {
	      *gp_set_reg |= (1u << 17);
	      printf("High\n");
	      sleep(1);
	  
	      *gp_clr_reg |= (1u << 17);
	      printf("Low\n");
	      sleep(1);
	    }
	  
	    return 0;
	  }
	  ```
	- Resetting GPFSET or GPFCLR raises undefined behavior.
	- [[volatile]] on register pointers
		- Good practice
		- Compiler wont optimize away repeated read/writes.
-