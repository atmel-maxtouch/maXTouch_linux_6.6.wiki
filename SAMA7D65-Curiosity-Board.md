Development Platform
--------------------

The maXTouch Linux driver testing and integration is done on the SAMA7D65 Curiosity Board.  The SOC used on the board is a Cortex A7 ARM MPU running up to 1GHZ. A pre-built demonstration Yocto project provides a basis for touch driver testing and integration.

This Github repository is based on the [Linux4SAM_sama7d65-2025.02](https://github.com/linux4sam/linux-at91/tree/linux4microchip%2Bsama7d65-2025.02) tag release.

In this Github repository, the demo project [sama7d65-2025-02_headless.zip](https://ww1.microchip.com/downloads/aemdocuments/documents/mpu32-direct/pub/demo/sama7d65-2025.02/linux4sam-poky-sama7d65_curiosity-headless-sama7d65-2025.02.zip)

This project should be extracted to a local directory on the user’s PC. The content will be updated and used on the
SAMA7D65 Curiosity board to develop and test the touch driver. Note that only the compressed kernel image (zImage)
and device tree blob (binary) or .dtb will be updated for testing.  The u-boot, at91bootstrap and the Yocto project layer files will not be modified.

The following link contains additional information regarding the demo projects for the SAMA5D3 Xplained board and
other supporting tools for the board:

https://www.at91.com/linux4sam/bin/view/Linux4SAM/Sama5d3XplainedMainPage
