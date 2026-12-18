# Bit-Banged I2C Master Driver

Software I2C master driver for the ESP32, written in C using ESP-IDF. The driver uses GPIO open-drain mode and direct GPIO register access instead of the ESP32 hardware I2C peripheral.

The project implements the I2C bus operations at bit level and was tested with two ESP32 boards: one running the bit-banged master and the other running the ESP-IDF I2C slave driver.

## Features

- Software-generated START, STOP and repeated-START conditions
- 7-bit slave addressing
- Master transmit, receive and combined write-read transactions
- Open-drain GPIO control using direct register access
- CPU cycle-counter delays for SCL timing
- SCL clock-stretch polling with a timeout
- Basic arbitration-loss detection when transmitting a HIGH bit
- Bus check and recovery using up to 9 SCL pulses

## Hardware Setup

The test setup uses two ESP-WROOM-32 boards.

| Master (bit-banged) | Slave (ESP-IDF) |
|---|---|
| GPIO 13 - SDA | GPIO 21 - SDA |
| GPIO 18 - SCL | GPIO 22 - SCL |
| GND | GND |

Connect both SDA lines and both SCL lines. Use external pull-up resistors from SDA and SCL to 3.3 V. The project test setup used 2.2 kΩ pull-ups.

## Project Structure

```text
components/
└── i2c_ops/
    ├── include/
    │   └── i2c_master.h
    └── i2c_master.c

main/
├── main.c                 # Master test application
└── CMakeLists.txt

test/
└── slave_node/
    └── main.c             # ESP-IDF slave test application

docs/
├── hardware_setup/
├── logs/
└── waveforms/
```

## Driver API

```c
esp_err_t i2c_master_init(i2c_master_bb_t *dev,
                          gpio_num_t sda,
                          gpio_num_t scl,
                          uint32_t i2c_freq);

esp_err_t i2c_master_wr(i2c_master_bb_t *dev,
                        uint8_t addr,
                        const uint8_t *data,
                        size_t len);

esp_err_t i2c_master_rd(i2c_master_bb_t *dev,
                        uint8_t addr,
                        uint8_t *data,
                        size_t len);

esp_err_t i2c_master_wr_rd(i2c_master_bb_t *dev,
                           uint8_t addr,
                           const uint8_t *wdata,
                           size_t wlen,
                           uint8_t *rdata,
                           size_t rlen);

bool i2c_master_bus_check(i2c_master_bb_t *dev);
esp_err_t i2c_master_bus_recover(i2c_master_bb_t *dev);
esp_err_t i2c_master_deinit(i2c_master_bb_t *dev);
```

Example initialization:

```c
i2c_master_bb_t bus;
ESP_ERROR_CHECK(i2c_master_init(&bus, GPIO_NUM_13, GPIO_NUM_18, 400000));
```

The address argument is the 7-bit slave address. `i2c_master_wr_rd()` sends the write phase, generates a repeated START, and then performs the read phase without issuing an intermediate STOP.

## Testing

The master test task repeatedly performs:

- A 7-byte write to slave address `0x71`
- A 5-byte read from the slave
- A combined 7-byte write and 5-byte read

The slave is configured with the ESP-IDF I2C slave driver and returns:

```text
11 22 33 44 55
```

The transaction logs and logic-analyzer captures are available under `docs/`. The captures show the write, read and combined transaction sequences. With a 400 kHz timing setting, the documented SCL measurement is approximately 285.7 kHz; actual bus frequency is lower than the requested value because of software overhead.

## Build and Flash

Requires ESP-IDF (tested with v5.5.3) and an ESP32 target.

For the master project:

```bash
idf.py set-target esp32
idf.py build
idf.py -p PORT flash monitor
```

Build and flash `test/slave_node` separately to the second ESP32. Connect the boards as shown above and ensure they share a common ground.

## Notes

- External pull-ups are required; the driver disables the ESP-IDF internal pull-ups.
- The implementation supports 7-bit addressing only.
- Each transaction is bit-banged by the CPU. The driver suspends task scheduling and enters a critical section while transferring a frame, so keep transactions short.
- The requested SCL frequency is a timing target, not a guaranteed bus frequency. Measure the bus when timing matters.
- This is a learning/reference implementation, not a drop-in replacement for the ESP32 hardware I2C driver. Validate electrical timing and error handling for the target hardware before using it in an application.
