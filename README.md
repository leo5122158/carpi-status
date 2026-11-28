# gary_backpack status page

Phone page that shows the car controller's battery voltage, ignition, override and Pi state over Bluetooth LE.

Open https://leo5122158.github.io/carpi-status/ in the **Bluefy** browser on iPhone (or Chrome on Android/desktop), hold the Pico's BOOTSEL button until the LED blinks 3 times, then tap **Connect** and pick **gary_backpack**.

The page can also reboot the Pi (PIN-protected, set in the Pico's main.py). Nothing else on the car can be switched from it.
