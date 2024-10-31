# 🧵 Zephyr Thread Example - Single Thread Implementation

## 🌟 1. Overview

This example demonstrates how to use `k_thread_create()` to dynamically create a thread in Zephyr RTOS, outputting a counter value every second within that thread.  
This project is specifically designed for the Zephyr-compatible hardware platform, with `CONFIG_SYS_CLOCK_TICKS_PER_SEC` set to 32768 Hz to match the target SoC's RTC time base.

Key Features:

- Demonstrates **run-time** thread creation (`k_thread_create()`)
- Custom stack size, priority, and thread options
- Uses `printf` for counter output (can be changed to `printk` or Zephyr Logging API)
- Can run on QEMU, `native_sim`, or physical boards

---

## 📁 2. Project Layout

```
.
├── src/
│   └── main.c          # Example main program
├── prj.conf            # Kconfig configuration
└── CMakeLists.txt      # CMake project configuration
```

---

## ⚙️ 3. Prerequisites

- **Zephyr development environment installed**
    - Follow official guide for installation and initialization:
        
        ```bash
        west init ~/zephyrprojectcd ~/zephyrprojectwest update
        ```
        
        [Official Zephyr Installation Guide](https://docs.zephyrproject.org/latest/develop/getting_started/index.html)
- **Required Tools**
    - CMake ≥ 3.20.0
    - Python ≥ 3.8 (per Zephyr official requirements)
    - Devicetree Compiler (DTC) ≥ 1.4.6
- **Hardware**
    - SoC development board, or other Zephyr-supported boards
    - If no hardware available, use `qemu_x86` or `native_sim` simulation

---

## 🚀 4. Build & Run

### 🖥️ 4.1 Simulation Environment (QEMU / Native Simulation)

```bash
west build -b qemu_x86 -p always .
west build -t run
```

Or use:

```bash
west build -b native_sim -p always .
west build -t run
```

### 🔧 4.2 Physical Development Board (Example)

```bash
west build -b <board> -p always .
```

> `-p always` means clean old files on every build, can be changed to `-p auto` for faster compilation.  
> `<BOARD>` should be replaced with the actual target board name.

---

## 📝 5. Code Walkthrough

### 🔍 5.1 Main Program (`main.c`)

```c
#define USER_STACKSIZE  2048
K_THREAD_STACK_DEFINE(user_stack, USER_STACKSIZE);

static void user_function(void *p1, void *p2, void *p3)
{
    while (1) {
        printf("[App-level] One-second counter in thread function = %d\n", counter);
        k_msleep(1000);
        counter++;
    }
}

int main(void)
{
    printf("Thread Example -- %s\n", CONFIG_BOARD_TARGET);

    k_thread_create(&user_thread, user_stack, USER_STACKSIZE,
                    user_function, NULL, NULL, NULL,
                    0, K_USER, K_NO_WAIT);

    return 0;
}
```

- **Thread Creation Method**: `k_thread_create()` configures thread at run-time
- **Stack Size**: `USER_STACKSIZE` = 2048 bytes
- **Priority**: `0` (lower numbers = higher priority)
- **Options**: `K_USER` (requires `CONFIG_USERSPACE=y` to enable user space; otherwise can be changed to `0`)
- **Delay**: `k_msleep(1000)` makes thread execute loop once per second

### ⚡ 5.2 Key `prj.conf` Settings

```ini
CONFIG_SYS_CLOCK_TICKS_PER_SEC=32768
CONFIG_LOG=y
CONFIG_LOG_MODE_MINIMAL=y
CONFIG_PRINTK=y
CONFIG_MAIN_STACK_SIZE=2048
CONFIG_ISR_STACK_SIZE=1024
CONFIG_SYSTEM_WORKQUEUE_STACK_SIZE=512
```

- **Clock**: Based on 32.768 kHz, suitable for low-power RTC timing
    
- **Logging**: Enable minimal mode (`LOG_MODE_MINIMAL`) and `printk`
    
- **Stack**: Main stack, ISR stack, and workqueue stack sizes
    
- For general projects, it's recommended to disable `CONFIG_LOG_MODE_MINIMAL` (set to n) to avoid preemption issues
    

---

## 📊 6. Expected Output

After startup, the console may display:

```
Thread Example -- <board>
[App-level] One-second counter in thread function = 0
[App-level] One-second counter in thread function = 1
[App-level] One-second counter in thread function = 2
...
```

The counter starts from 0 and increments every second.

---

## ⚠️ 7. Common Pitfalls

1. **`K_USER` Compatibility**
    - If `CONFIG_USERSPACE=y` is not enabled, `K_USER` may have no effect or impact thread creation on some platforms.
    - Solutions:
        - No Userspace → Change `K_USER` to `0`
        - To demonstrate Userspace → Add `CONFIG_USERSPACE=y` in `prj.conf` and configure memory domains
2. **Insufficient Stack**
    - If thread uses additional functions or complex calculations during runtime, increase `USER_STACKSIZE` appropriately
3. **Time Base Differences**
    - Non-32.768 kHz platforms need to adjust `CONFIG_SYS_CLOCK_TICKS_PER_SEC`
4. **Output Methods**
    - `printf` has limited functionality in some minimal libc configurations, recommend using `printk` or `LOG_INF()`

---

## 🔧 8. Extend This Example

- **Multi-threading**: Create multiple threads to handle different tasks
- **Synchronization Mechanisms**: Use `k_sem`, `k_msgq`, or `k_mutex`
- **Compile-time Creation**: Switch to `K_THREAD_DEFINE()` to reduce run-time overhead

---

## 📄 9. License

This project is licensed under the [Apache 2.0 License](https://claude.ai/chat/LICENSE).

---

**Author:** Benjamin Joseph Chen  
**Email:** [bjchentc@gmail.com](mailto:bjchentc@gmail.com)

