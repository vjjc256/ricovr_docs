# Ricovr Device Architecture

The Ricovr architecture is based on a pair of MCUs operating in a master/slave configuration: an ESP32 acting as the **master** (or **host**), and an STM32 acting as the **slave**. The ESP32 and STM32 are located on separate boards which communicate via a serial connection and several GPIO lines. The ESP32 controls the STM32 board's power (this board is known as the **pd_block** or Photodiode Block board), and thus can reset the STM32 at will. Broadly speaking, the STM32 controls lower-level functions like driving the motors and the photodiode, and collecting brightness data; the ESP32 drives the user interface (touchscreen), collects log data, and controls STM32 FW updates.

## Theory of Operation

The two MCUs communicate via a simple packet protocol. All packet exchanges are initiated by the ESP32 **host**, which issues commands that the STM32 responds to with an ACK or NAK, carrying out the specified command if possible. This protocol and the commands it supports are described in detail in the [Ricovr Packet Protocol](02_protocol.md).




