# Mini Demo:

[![Mini Demo](https://github.com/naelolaiz/esp32_wifiAP_httpServer_signalGenerator/blob/master/doc/output.gif)](https://www.youtube.com/watch?v=5VNwTInhKR0)

## Debugging SPI:
* Yellow: CLK
* Green: FSYNC (CS for AD9833 - enabled here)
* Pink: DATA (MOSI)
* Light Blue: CS for MCP41010 (not enabled here)
![](https://github.com/naelolaiz/esp32_wifiAP_httpServer_signalGenerator/blob/master/doc/Debugging_SPI.jpg)

Another view (without CS):
![](https://github.com/naelolaiz/esp32_wifiAP_httpServer_signalGenerator/blob/master/doc/Debugging_SPI_view2.jpg)

Note that the previous screenshots show SPI signals not working with the devices because not changing CS/FSync in advance. I currently set spi_device_interface_config_t::cs_ena_pretrans to 3 and it is working, but it could probably be reduced even more.
## Working!
HTML:
![](https://github.com/naelolaiz/esp32_wifiAP_httpServer_signalGenerator/blob/master/doc/Screenshot_20220202_094609.png)
Scope:
![](https://github.com/naelolaiz/esp32_wifiAP_httpServer_signalGenerator/blob/master/doc/scope_default_triangle_415Hz.png)
![](https://github.com/naelolaiz/esp32_wifiAP_httpServer_signalGenerator/blob/master/doc/scope_sine_1Khz.png)
## Working on the new GUI
Added separated controls for the two channel registers.
![](https://github.com/naelolaiz/esp32_wifiAP_httpServer_signalGenerator/blob/master/doc/new_controls_two_channel_registers.png)
Sweep controls (not connected yet)
![](https://github.com/naelolaiz/esp32_wifiAP_httpServer_signalGenerator/blob/master/doc/new_ui_with_sweep_control.png)