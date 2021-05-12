Mood light made of Arduino and connected to Android.
<br/>

## Hardware
* Arduino nano V3
* LED (7 SMD RGB LED)
* Bluetooth module (HC-06)
* Galaxy 
* Lamp case made of 3D printing.
<br/>

## Architecture
* Simple Architecture

![architecture_simple](https://user-images.githubusercontent.com/47246760/113110359-f07a2b80-9241-11eb-87f1-a755ab396c9a.png)
<br/>

## Usage
1. Connect the Arduino nano board to the laptop.
2. Connect the LED sensor and Bluetooth module to the board.
3. Write a code for LED sensor operation in Arduino IDE using a laptop.
4. Add two permissions to AndroidManifest.xml in Android Studio on your laptop. 
   <uses-permission android:name="android.permission.BLUETOOTH" />
   <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
5. Writes code to IoTFragment.java in Android Studio.
   * Obtain and save the UUID of the Android device to be used.
     
     ![UUID](https://user-images.githubusercontent.com/47246760/113103964-e6a0fa00-923a-11eb-90f1-6c8429a2f08a.png)
     
   * Save the MAC address of the Bluetooth module. 
    
     ![MACaddress](https://user-images.githubusercontent.com/47246760/113103975-eacd1780-923a-11eb-9696-f10eab4103cf.png)  

   * Code which data to pass to the Bluetooth module when the app presses which button.
<br/>

## Demo
   https://user-images.githubusercontent.com/47246760/113103836-c1ac8700-923a-11eb-87a1-6dbeee3239b5.mp4