AI-Powered Environmental Pollution Detection System

## How to Run the Project

1. Upload `arduino_code.ino` to your Arduino board using Arduino IDE  
2. Connect Arduino to your computer via USB  
3. Find your Arduino COM port and update `SERIAL_PORT` in `pollution_ai.py`  
4. Install required Python packages:  
   ```
   pip install pyserial colorama
   ```
5. Run the Python script:  
   ```
   python pollution_ai.py
   ```
6. View live humidity, temperature, and pollution status in console
