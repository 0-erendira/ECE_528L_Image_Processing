# ECE 528/L - Robotics and Embedded Systems with Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

## Image Processing Lab
The Image Processing lab interfaces with the following:

* User LEDs and push buttons of the TI MSP432 LaunchPad
* Adafruit 1.8" Color TFT LCD Display with microSD Card Breakout - ST7735R - [Product Link](https://www.adafruit.com/product/358)

The `img` folder contains the source images (`cat.jpg` and `pikachu.png`). They were converted to the
`cat` and `pikachu` arrays in the CCS project using `tools/image_to_st7735.py`.

# ECE 528/L Lab 6 — Image Processing

## Overview

This lab uses the MSP432 and an ST7735 LCD connected over SPI to display images and apply Sobel edge detection. The program converts each selected image to grayscale and uses changes in pixel brightness to detect edges.

## Analysis and Results

- **LCD startup.** The program is expected to run character, graphics, and shape tests before displaying the original cat image.
- **Image selection.** Pressing S1 is expected to cycle between the original Cat and Pikachu images. Each press advances the selection once, and LED1 stays off while an original image is displayed.
- **Edge detection.** The first S2 press after selecting an original image is expected to display its Sobel output and turn LED1 on. Strong edges appear bright, while areas with little change in brightness appear dark.
- **Name and color screen.** The next S2 press is expected to display a name on a white background in the upper half of the LCD and a favorite color in the lower half. Further S2 presses alternate between this screen and the edge image. Pressing S1 selects the next original image and resets the S2 sequence.

## Known Issues or Limitations

- The MSP432 has enough SRAM for one edge-image buffer in this lab. The program reuses that buffer and computes the selected image’s edges on demand, so the edge view takes slightly longer to appear than the original image.
- Sobel operates on grayscale brightness. A boundary between two colors with similar grayscale values may appear faint even when the colors look distinct in the original image.

## Author Contributions

Jose Flores and Erendira Miranda worked together on this lab.
