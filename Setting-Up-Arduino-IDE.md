# Setting Up Arduino IDE

### Step 1:
- Download and install the latest version of [Arduino IDE](https://www.arduino.cc/en/software)

### Step 2:
- Open Arduino IDE
- Go to **File > Preferences**
- Uncheck the **Check for updates on startup** button
- In the text box next to **Additional Board Manager URLs** copy and paste the following URL and click the **OK** button
`https://files.seeedstudio.com/arduino/package_seeeduino_boards_index.json`

![](https://github.com/Destination-SPACE/Weather-Station-r3/blob/main/assets/boardManagers.PNG)

- Wait for everything to finalize
- Go to **Tools > Board: > Board Manager...**
- In the search box enter `Seeed SAMD Boards`
- Click **Install**

### Step 3:
- Go to **Sketch > Include Libraries > Manage Libraries...**

![](https://github.com/Destination-SPACE/Weather-Station-r3/blob/main/assets/libraryManager.PNG)

- In the search box enter `Adafruit SSD1306`
- Click **Install**
- In the search box enter `Adafruit GFX`
- Click **Install**
- In the search box enter `Adafruit BME280 Library`
- Click **Install**
- In the search box enter `Adafruit Unified Sensor`
- Click **Install**

### Step 4:
- Plug Weather Station into computer with USB-C cable
- Go to **Tools > Board: > Seeed SAMD > Seeeduino XIAO**
- Go to **Tools > Port** and select available COM port
- Make sure the remaining settings are as shown below

![](https://github.com/Destination-SPACE/Weather-Station-r3/blob/main/assets/tools.PNG)

## Uploading Code using Arduino IDE
- Open the program you would like to upload
- Click the teal arrow near the top left to upload your code
- Wait for the code to compile and upload. This will open your file manager and close it.
- Once your OLED display is reading weather data you can unplug your weather station.