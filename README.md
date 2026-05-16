# SD CSV writer demo
Example application which creates a text file on an SD card using ThreadX and FileX.

This application is built on VSCode Getting Started Template (alif_vscode-template)

Please follow the template project's [Getting started guide](https://github.com/alifsemi/alif_vscode-template/blob/main/doc/getting_started.md) to set up the environment.

## Brief description
The application opens the SD card media, creates `numbers.csv`, writes comma-separated values from 0 to 100, flushes the media, closes the file, and then closes the SD card media.
- ThreadX FILEX provides the FAT file system implementation.
- A readily formatted SD card is expected. Partition should be smaller than 32GIB
- Output filename is `numbers.csv`
- printf is retargeted to UART4 or UART2 based on BSP setting for each devkit
