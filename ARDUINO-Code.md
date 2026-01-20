<h3>4. MICROPYTHON CODE</h3>
<pre style="background-color: #f4f4f4; padding: 15px; border: 1px solid #ccc; border-radius: 5px; overflow-x: auto;">
<code>
from machine import Pin, time_pulse_us
import time

# ---------- Ultrasonic Pins ----------
trig = Pin(27, Pin.OUT)
echo = Pin(26, Pin.IN)

# ---------- Motor Pins ----------
IN1 = Pin(18, Pin.OUT)
IN2 = Pin(19, Pin.OUT)

# ---------- Function to get distance ----------
def get_distance():
    trig.off()
    time.sleep_us(2)
    trig.on()
    time.sleep_us(10)
    trig.off()
    
    duration = time_pulse_us(echo, 1, 30000)  # timeout 30ms
    if duration < 0:
        return -1
    distance = (duration * 0.0343) / 2
    return distance

# ---------- Motor Functions ----------
def motor_clockwise():
    IN1.on()
    IN2.off()
    print("Motor: CLOCKWISE")

def motor_anticlockwise():
    IN1.off()
    IN2.on()
    print("Motor: ANTICLOCKWISE")

def motor_stop():
    IN1.off()
    IN2.off()
    print("Motor: STOP")

# ---------- Main Loop ----------
while True:
    dist = get_distance()
    
    if dist == -1:
        print("No object detected")
        motor_stop()
    else:
        print("Distance:", round(dist, 2), "cm")
        
        if dist <= 15:
            motor_clockwise()
        else:
            motor_anticlockwise()
            
    time.sleep(0.5)
</code>
</pre>
