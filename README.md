# GREG

GREG is a custom SBC designed to act as the main computer for a rover. It is built around the Allwinner T527 SoC and includes custom memory, power management, connectivity, camera, display, sensor, and motor-control hardware.

## Hardware

- SoC: Allwinner T527
- RAM: 2 GB Samsung LPDDR4
- PMIC: AXP717-family
- Storage: MicroSD
- Networking: Ethernet
- Connectivity: 2× USB-A + 1× USB-C
- Display: HDMI + 5" LCD interface
- Cameras: 3-camera support (2 with multiplexing)
- Sensors: 6× ToF + LiDAR
- Debug: UART/debug connector
- Expansion: External breakout connector

## Motor Driver

Motor control is handled by a separate PCB instead of the T527.

- MCU: STM32G4
- Motor drivers: 3× DRV8262
- Motors: 6× brushed DC motors with built-in encoders

Separating the motor controller from the SBC keeps the main PCB free from clutter and noise.

## Schematics

SBC - [SEE SCHEMATICS](<Schematics(PDF)/GREG.pdf>)  
Motor Driver - [SEE SCHEMATICS](<Schematics(PDF)/GREG-MTRDRV.pdf>)

## Routing

### Motor Driver

![Driver Routes](Assets/MTR_DRV_ROUTES.png)
![Driver](Assets/MTR_DRV.png)

### SBC

<img width="782" height="500" alt="image" src="https://github.com/user-attachments/assets/69a2da69-5130-41e0-a86e-c98f88f20f30" />
<img width="782" height="500" alt="image" src="https://github.com/user-attachments/assets/410263b0-6710-411d-b98f-3f6232f573f7" />

### JLCPCB BOM

| Item | Cost (USD) |
|---|---:|
| Motor Driver | $8.00 |
| Driver Assembly | $89.11 |
| GREG | $520.35 |
| Shipping | $37.17 |
| Discount | -$30.00 |
| **Total** | **$624.63** |

SEE [BOM](BOM.csv)
![JLCPCB](Assets/JLC.png)

## Author

Shaurya (Electronics) - [@GoTouchGra55](https://github.com/GoTouchGra55)  
