# Distance Sensor Network

Three Raspberry Pi computers: one measures a distance, one passes the data on, one shows it live. A networking lab from my engineering degree.

The full report, in French, is in this repository (PDF).

## How it works

```
Sensor (RPi 1)  --Ethernet-->  Router (RPi 3)  --ad hoc Wi-Fi-->  Display (RPi 2)
```

1. **Sensor:** an ultrasonic sensor sends a pulse and times its echo. The time gives the distance, which is sent over UDP about ten times per second.
2. **Router:** forwards the packets from the wired network to the wireless one.
3. **Display:** shows the distance in a window that turns red below 20 cm, orange up to 50 cm and green beyond.

| File | Runs on | Role |
|---|---|---|
| `mesure.py` | Sensor | Measures the distance and sends it |
| `serveur_udp.py` | Display | Prints each value received, to test the network |
| `serveur_udp_gui.py` | Display | Shows the distance in the coloured window |

## Set up the network

The addresses below are an example. Use your own, and put the address of the display in `UDP_IP` (`mesure.py`) and `IP` (`serveur_udp_gui.py`).

| Computer | Example address |
|---|---|
| Sensor | `10.4.1.2` |
| Router | `10.4.1.1` (Ethernet) and `10.4.2.1` (Wi-Fi) |
| Display | `10.4.2.2` |

```bash
# On the router: allow it to forward packets
sudo sysctl -w net.ipv4.ip_forward=1

# On the sensor
sudo ip route add default via 10.4.1.1

# On the display
sudo ip route add default via 10.4.2.1
```

## Run it

You need Python 3, `RPi.GPIO` on the sensor and `tkinter` on the display. The sensor uses GPIO pins 23 (trigger) and 24 (echo). Start the display first:

```bash
# On the display
python3 serveur_udp_gui.py

# Then on the sensor
python3 mesure.py
```

## Author

Hamza Skali, [hamzaskali.com](https://hamzaskali.com)
