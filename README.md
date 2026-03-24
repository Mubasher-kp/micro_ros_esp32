# ESP32 micro-ROS — ROS 2 Publisher & Subscriber via Serial

A minimal micro-ROS example running on **ESP32** using **Arduino IDE**.  
The ESP32 acts as a micro-ROS node: it subscribes to `/esp32_command` (Int32),  
multiplies the value by 10, and publishes the result on `/esp32_reply` (Int32).

---

## Architecture

```
+------------------+        Serial (USB)        +--------------------+
|   ROS 2 PC       |  <---------------------->  |   ESP32            |
|                  |                            |                    |
|  micro_ros_agent | <-- /esp32_reply (Int32)-- | publisher          |
|                  | --> /esp32_command(Int32)-> | subscriber         |
|  ros2 topic pub  |                            |  callback:         |
|  ros2 topic echo |                            |  reply = cmd * 10  |
+------------------+                            +--------------------+
```

---

## Requirements

### Hardware
- ESP32 development board (ESP32 DevKit, ESP32-WROOM, etc.)
- USB cable (data-capable, not charge-only)
- Linux PC with ROS 2 installed

### Software
| Tool | Version |
|---|---|
| ROS 2 | Humble (recommended) |
| Arduino IDE | 2.x |
| ESP32 Arduino Core | Latest via Boards Manager |
| micro_ros_arduino library | Latest (matching ROS 2 distro) |
| micro_ros_agent | Installed in ROS 2 workspace |

---

## Installation

### 1. Install ESP32 support in Arduino IDE

1. Open Arduino IDE → **File → Preferences**.
2. Add this URL to *Additional Boards Manager URLs*:
   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
3. Go to **Tools → Board → Boards Manager**, search `esp32`, install **esp32 by Espressif Systems**.

### 2. Install micro-ROS Arduino library

1. Go to **Sketch → Include Library → Manage Libraries**.
2. Search `micro_ros_arduino`.
3. Install **micro_ros_arduino** by micro-ROS team (match version to your ROS 2 distro, e.g. Humble).

### 3. Install micro-ROS agent on PC

```bash
# Source ROS 2
source /opt/ros/humble/setup.bash

# Install micro-ROS agent
pip install micro-ros-agent

# OR build from source in your workspace
cd ~/ros2_ws
git clone https://github.com/micro-ROS/micro_ros_setup.git src/micro_ros_setup
colcon build
source install/local_setup.bash
ros2 run micro_ros_setup create_agent_ws.sh
ros2 run micro_ros_setup build_agent.sh
```

---

## ESP32 Sketch

File: `esp32_microros/esp32_microros.ino`

```cpp
#include <Arduino.h>
#include <micro_ros_arduino.h>

#include <rcl/rcl.h>
#include <rclc/rclc.h>
#include <rclc/executor.h>
#include <std_msgs/msg/int32.h>

rcl_publisher_t publisher;
rcl_subscription_t subscriber;
rclc_executor_t executor;
rclc_support_t support;
rcl_allocator_t allocator;
rcl_node_t node;

std_msgs__msg__Int32 pub_msg;
std_msgs__msg__Int32 sub_msg;

#define RCCHECK(fn) { rcl_ret_t temp_rc = fn; if((temp_rc != RCL_RET_OK)){while(1){delay(100);}} }
#define RCSOFTCHECK(fn) { rcl_ret_t temp_rc = fn; (void)temp_rc; }

void subscription_callback(const void * msgin) {
  const std_msgs__msg__Int32 * msg = (const std_msgs__msg__Int32 *) msgin;
  pub_msg.data = msg->data * 10;
  RCSOFTCHECK(rcl_publish(&publisher, &pub_msg, NULL));
}

void setup() {
  Serial.begin(115200);

  // Initialize serial transport for micro-ROS
  set_microros_transports();

  delay(2000);

  allocator = rcl_get_default_allocator();
  RCCHECK(rclc_support_init(&support, 0, NULL, &allocator));

  RCCHECK(rclc_node_init_default(&node, "esp32_node", "", &support));

  RCCHECK(rclc_publisher_init_default(
    &publisher, &node,
    ROSIDL_GET_MSG_TYPE_SUPPORT(std_msgs, msg, Int32),
    "esp32_reply"));

  RCCHECK(rclc_subscription_init_default(
    &subscriber, &node,
    ROSIDL_GET_MSG_TYPE_SUPPORT(std_msgs, msg, Int32),
    "esp32_command"));

  std_msgs__msg__Int32__init(&pub_msg);
  std_msgs__msg__Int32__init(&sub_msg);

  RCCHECK(rclc_executor_init(&executor, &support.context, 1, &allocator));
  RCCHECK(rclc_executor_add_subscription(
    &executor, &subscriber, &sub_msg,
    &subscription_callback, ON_NEW_DATA));
}

void loop() {
  RCSOFTCHECK(rclc_executor_spin_some(&executor, RCL_MS_TO_NS(10)));
  delay(10);
}
```

---

## Running

### Step 1 — Flash ESP32
1. Open sketch in Arduino IDE.
2. **Tools → Board** → select your ESP32 board (e.g. `ESP32 Dev Module`).
3. **Tools → Port** → select `/dev/ttyUSB0` (or your port).
4. **Sketch → Upload** → wait for `Done uploading`.
5. **Do NOT open Serial Monitor** — it blocks the port.

### Step 2 — Set port permissions (Linux)
```bash
sudo chmod 666 /dev/ttyUSB0
# OR add user to dialout group (permanent fix):
sudo usermod -aG dialout $USER
# then logout and login again
```

### Step 3 — Start micro-ROS agent (Terminal 1)
```bash
source /opt/ros/humble/setup.bash
ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyUSB0 -b 115200 -v6
```

Press the **EN/RST button** on ESP32 after starting the agent.

**Expected output:**
```
[info] | Root.cpp | create_client    | session established | client_key: 0x...
[info] | ProxyClient.cpp | create_publisher  | publisher created  | topic: esp32_reply
[info] | ProxyClient.cpp | create_subscriber | subscriber created | topic: esp32_command
```

### Step 4 — Publish a command (Terminal 2)
```bash
source /opt/ros/humble/setup.bash
ros2 topic pub /esp32_command std_msgs/msg/Int32 "{data: 5}"
```

### Step 5 — Read ESP32 reply (Terminal 3)
```bash
source /opt/ros/humble/setup.bash
ros2 topic echo /esp32_reply
# Expected: data: 50  (5 x 10)
```

### Step 6 — Verify node and topics (Terminal 4)
```bash
ros2 node list
# /esp32_node

ros2 topic list
# /esp32_command
# /esp32_reply
```

---

## How it works

| Component | Role |
|---|---|
| `set_microros_transports()` | Initializes USB-serial as micro-ROS transport layer |
| `rclc_support_init` | Boots micro-ROS DDS context |
| `esp32_node` | ROS 2 node running on ESP32 |
| `/esp32_command` | ROS 2 topic ESP32 subscribes to (Int32 input) |
| `/esp32_reply` | ROS 2 topic ESP32 publishes to (Int32 output = input x 10) |
| `rclc_executor_spin_some` | Processes incoming messages in the loop |
| `micro_ros_agent` | Bridge between ROS 2 DDS and ESP32 serial |

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Agent shows no `session established` | Press EN/RST on ESP32 after agent starts |
| `topic does not appear to be published` | Session not established — check agent terminal first |
| Port permission denied | `sudo chmod 666 /dev/ttyUSB0` |
| Upload fails | Close Serial Monitor, check board/port selection |
| `set_microros_transports` not found | Reinstall `micro_ros_arduino` library matching your ROS 2 distro |
| ESP32 stuck in `RCCHECK` error loop | Agent not running when ESP32 boots — start agent first, then reset ESP32 |

---

## Project Structure

```
esp32-microros/
├── esp32_microros/
│   └── esp32_microros.ino    # Main Arduino sketch
└── README.md
```

---

## License

MIT License — free to use, modify and distribute.

---

## References

- [micro-ROS Arduino GitHub](https://github.com/micro-ROS/micro_ros_arduino)
- [micro-ROS Official Docs](https://micro.ros.org/docs/tutorials/core/first_application_rtos/freertos/)
- [ROS 2 Humble Docs](https://docs.ros.org/en/humble/)
