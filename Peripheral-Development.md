## UART Communication 


## Serial Peripheral Interface (SPI)
SPI is a synchronous (clock synchronized) full-duplex (both ways, simultaneously) communication interface.

### Wires and Explanation
There are three (half-duplex) or four (full-duplex) connections in SPI. The STM32 can be configured either way, but for this case we’ll assume a full-duplex setup. The four lines are:
| Line | Description                                        |
| :--: | :------------------------------------------------- |
| SCLK | Clock (master is the source for this)              |
| MOSI | Master out/Slave in (output from master)           |
| MISO | Master in/Slave out (output from slave)            |
| CS   | Chip select (master uses to indicate transmission) |

### Nucleo Board Pinout
![](https://os.mbed.com/media/uploads/jeromecoutant/nucleo_l476rg_arduino_right_2017_4_21.png)
The STM32 and the Nucleo board have support for multiple SPI buses. In my example, I used SPI1. The [Arm Mbed site](https://os.mbed.com/platforms/ST-Nucleo-L476RG/) seems to have the best pinout diagrams. I used the following connections (STM32/Nucleo board pins):
| Pin     | Configuration            |
| :-----: | :----------------------- |
| PB3/D3  | SPI1_SCLK                |
| PA7/D11 | SPI1_MOSI                |
| PA6/D12 | SPI1_MISO                |
| PB6/D10 | GPIO_Output (for SPI_CS) |

These connections are configured in the IDE project’s .ioc file (under Connectivity > SPI1), except for CS. The chip select GPIO is just configured as a GPIO Output. This means we express in code whenever we wish to send a message from the master.

### Basic HAL functions
The best resource I found for the SPI Hardware Abstraction Layer (HAL) function was the source itself. These can be found in “<Project Directory>\Drivers\STM32L4xx_HAL_Driver\”. I mostly used the stm32l4xx_hal_spi.c file in “Src\”.

Most initialization code of the will be created for you automatically once you configure the SPI interface in the .ioc file. After this, the only thing you should have to do is initialize the chip select pin using:
~~~c
HAL_GPIO_WritePin(GPIOB, GPIO_PIN_6, GPIO_PIN_SET);
~~~
I put this in MX_SPI1_Init(). Note: All programming must be done in the _/* USER CODE ____ */_ sections, or your work will be lost!

Transmission is fairly simple. You can use HAL_SPI_Transmit() to send data:
~~~c
HAL_SPI_Transmit(&hspi1, txData, txDataSize, HAL_MAX_DELAY);
// hspi1 is the automatically created spi structure
// txData is the data you wish to send
// txDataSize is the size of txData in bytes (or a lower number if you only want to send a portion)
// HAL_MAX_DELAY instructs the function to wait indefinitely for the txData to be fully transmitted.
~~~
In the example, txData is a pointer to an array of characters. It could also be a pointer to a structure, but keep in mind how the structure is packed if you plan to send it this way.

In addition, we must properly set the CS pin:
~~~c
// Set CS pin low for master transmit.
HAL_GPIO_WritePin(GPIOB, GPIO_PIN_6, GPIO_PIN_RESET);
HAL_SPI_Transmit(&hspi1, txData, txDataSize, HAL_MAX_DELAY);
HAL_GPIO_WritePin(GPIOB, GPIO_PIN_6, GPIO_PIN_SET);
~~~

The example program can be found on our GitHub [here](https://github.com/UCI-CubeSat/STM32-Avionics-Examples/tree/STM32-SPI-Tyler).

### Resources
* [STM32L476RG Nucleo Board Pinout](https://os.mbed.com/platforms/ST-Nucleo-L476RG/)
* [DigiKey - STM32 SPI Tutorial](https://www.digikey.com/en/maker/projects/getting-started-with-stm32-how-to-use-spi/09eab3dfe74c4d0391aaaa99b0a8ee17)
* [Official STM32 SPI Examples](https://github.com/STMicroelectronics/STM32CubeL4/tree/master/Projects/NUCLEO-L476RG/Examples/SPI)
* [ST-LINK Driver Download (may need ST account)](https://www.st.com/en/development-tools/stsw-link009.html)
* [Example Program (spi_testing)](https://github.com/UCI-CubeSat/STM32-Avionics-Examples/tree/STM32-SPI-Tyler)