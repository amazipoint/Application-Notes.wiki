    The uboot and kernel SPI driver will check the vendor id and chip id of SPI flash to determine the size of SPI flash. So, if there is no recognized record in the spi driver, both uboot and kernel may report error message and cause carsh. This is a very critical issue.

    How to add new SPI Flash record ?
    For uboot, please check the file in uboot\drivers\spi_flash.c
    For kernel, please check the file in linux-2.6.36.x\drivers\mtd\ralink\ralink_spi.c

    Taking SPI Flash chip EN25QH256A as example, you should add following record in to the driver code : 

static struct chip_info chips_data [] = {
    ...
            { "EN25QH256A",   0x1c, 0x70191c70, 64 * 1024, 512, 1 }, // EN25QH256A
    ...
};