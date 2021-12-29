# Introduction

The Idea of ZX-Poly was born in 1994 when ZX-Spectrum was still popular in former USSR but unfortunately after "iron curtain" down, PC computers started to force out speccy from Russian computer market and the idea was born too late to get hardware implementation. In opposite to other attempts to resolve colour issue of Speccy, ZX-Poly doesn't have any magic under the hood and the main idea is the use of one CPU per a colour component, it allows to save work speed without use of any special hardware video accelerators.
Technical characteristics
 - CPU: 4xZ80 (3.5 Mhz)
 - RAM: 512 kB (128 KB per CPU module)
 - ROM: Basic 48, Basic 128, TR-DOS 

# Ports
## Modified ZX128 port (#7FFD)

Each CPU module has its own ZX128 port For Write
 - bit 0,1,2 the RAM page index to be placed in 0xC000-0xFFFF
 - bit 3 the current RAM page as video memory (0 - RAM 5, 1 - RAM 7)
 - bit 4 the current ROM (0 - Basic 128, 1 - Basic 48)
 - bit 5 lock the port to prevent it from changes
 - __bit 6 flag to replace ROM by the RAM 0 page, writing operations into the memory area allowed only if #3D00 is not locked__
 - __bit 7 flag to disabe INT for CPU0, it works only if #3D00 and #7FFD are not locked__ 

## The Main ZX-Poly port (#3D00)
### For Write
 - bit 0 if it is reset, then /WAIT will be active for CPU1-CPU3 modules. After reset the bit is 0.
 - bit 1 if set the register then it will initiate /RESET signal for all CPU(0-3) with reading of first 3 bytes from inside ZX-Poly registers R1-R3.
 - bit 2,3,4 the bits allow to set current video mode
   - 0 - Standard ZX Video mode, CPU0 memory as source
   - 1 - Standard ZX Video mode, CPU1 memory as source
   - 2 - Standard ZX Video mode, CPU2 memory as source
   - 3 - Standard ZX Video mode, CPU3 memory as source
   - 4 - ZX-Poly video mode, 256x192, 16 colors per pixel
       - Red from CPU0 memory
       - Green from CPU1 memory
       - Blue from CPU2 memory
       - Bright from CPU3 memory 
   - 5 - ZX-Poly Hi-Res mode, 512x384, pixels colorized by their attributes are placed in chess order on screen
   - 6 - ZX-Poly mix video mode, 256x192, 16 colors per pixel, works as mode 4 but masks area by INK color defined in attribute of module CPU0 if INK and PAPER colors in the attribute are the same   
   - 7 - ZX-Poly mix video mode, 256x192, 16 colors. ZX-Poly 16 colors will be processed only for blocks which attribute has set FLASH bit, but if INK and PAPER are the same then INK will be in use to fill the block. Blocks which FLASH is off will be processed as in standard ZX-Spectrum mode.     
 - bit 5,6 the bits work only for CPU0, they define index of CPU which memory will be mapped for CPU0 as IO area, any CPU0 writing operation to the mapped memory will be generating /NMI for mapped CPU and any reading operation will be generating /INT for mapped CPU (but #7FFD and #3D00 are not excluded in the mode and can't be used as mapped ports), after reset the value of the bits 00, the mechanism is turned off.
 - bit 7 lock the port and turn off ZX-Poly interruption features 

### For Read

 - bit 0,1 the bits contain index of module (0,1,2,3)
 - bit 2 it shows that IO writing operations have been disabled for the module CPU
 - bit 3 it shows that memory writing operations have been disabled for the module CPU
 - bit 4 it shows that memory area of the module is mapped as IO for CPU0 module
 - bit 5,6,7 memory offset in 64kB pages for the module memory in common memory heap 

## Local ZX-Poly module registers

Each ZX-Poly module has own ports which can be written only by CPU placed on the module or CPU with higher priority (CPU0->CPU1->CPU2->CPU3) The Formula to calculate of register port address is `(module_index<<12)|(register_index<<8)|#FF`

### Register ZX-PolyR0 (#X0FF)
#### For Write
 - bit 0,1,2 define the offset of module memory in global memory heap in 64kB pages, just after reset the value of the bits is module_index<<1
 - bit 3 disable memory write for the module CPU
 - bit 4 disable IO port write for the module CPU
 - bit 5 make local /RESET for the module CPU, first bytes after the reset will be read from inside module registers
 - bit 6 send /NMI to the module CPU
 - bit 7 send /INT to the module CPU 

#### For Read

 - bit 0 shows that HALT is active for module CPU
 - bit 1 shows that /WAIT is active for module CPU
 - bit 2,3,4,5,6,7 contain packed address which was placed on bus by module CPU in M1 cycle
   - bit 2 = ADDR1
   - bit 3 = ADDR2
   - bit 4 = ADDR8
   - bit 5 = ADDR12
   - bit 6 = ADDR14
   - bit 7 = ADDR15 

### Register ZX-PolyR1 (#X1FF)
#### For Write
 - bit 0,1,2,3 each bit shows CPU which must be notified if the CPU module meet HALT command
 - bit 4 disable NMI for the module CPU (just off the CPU pin)
 - bit 5 (actual only for CPU0) disable 7FFD port visibility during active IO mapping process
 - bit 6 if the bit is set then /INT will be sent to marked CPUs if HALT command is meet
 - bit 7 if the bit is set then /NMI will be sent to marked CPUs if HALT command is meet 
#### For Read
 For read the register contains the first command byte to be read by its CPU module just after local reset.

### Register ZX-PolyR2 (#X2FF)
#### For Write
 The Lower byte of the stop address for its CPU module.
#### For Read
 For read the register contains the second command byte to be read by its CPU module just after local reset.

### Register ZX-PolyR3 (#X3FF)
#### For Write
 The High byte of the stop address for its CPU module. 
#### For Read
  For read the register contains the third command byte to be read by its CPU module just after local reset.

# Stop-address mechanism

If #3D00 is not locked and the module is not in processing of local reset then system check every M1 cycle, the address placed by module CPU on the bus with the address written as `(R3<<8)|R2` and if they are not zero and equal then the module CPU will be stopped by /WAIT signal. Together with local reset the mechanism allows to make some pseudo-synchronization of CPUs in system. 