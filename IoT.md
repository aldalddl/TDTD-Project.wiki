Mood light made of Arduino and connected to Android.

## Hardware
* Arduino nano V3
* LED (7 SMD RGB LED)
* Bluetooth module (HC-06)
* Galaxy 
* Lamp case made of 3D printing.

## Usage
1. Connect the Arduino nano board to the laptop.
2. Connect the LED sensor and Bluetooth module to the board.
3. Write a code for LED sensor operation in Arduino IDE using a laptop.
4. Add two permissions to AndroidManifest.xml in Android Studio on your laptop. 
   <uses-permission android:name="android.permission.BLUETOOTH" />
   <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
5. Writes code to IoTFragment.java in Android Studio.
   * Obtain and save the UUID of the Android device to be used.
    
     // SPP UUID service (you must edit this line)

     private static final UUID MY_UUID = UUID.fromString("00001101-0000-1000-8000-00805F9B34FB");
   * Save the MAC address of the Bluetooth module. 
    
     // MAC-address of Bluetooth module (you must edit this line)

     private static String address = "98:D3:36:71:60:35";
   * Code which data to pass to the Bluetooth module when the app presses which button.

## Demo
   