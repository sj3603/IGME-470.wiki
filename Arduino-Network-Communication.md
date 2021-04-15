# Arduino WIFININA

## Team Members
Sijal Jaradat

[Isaac Mcnutt](https://isaac-mcnutt-imge470-pcomp.blogspot.com/2021/04/arduino-network-communications.html)

## Project
This project was a pretty straightforward and simple one. Ike and I set up our Arduinos to communicate over Wi-Fi to send data readings. More specifically, we had knobs on each of our boards returning a value of some kind, depending on how far its turned. We then use the data of the other person to determine the intensity of the led on our own board (i.e. if Ike turns his knob up, my light gets brighter, if I turn my knob down, his light gets dimmer). It was pretty straightforward and easy to setup, and also incredibly easy to test solo by connecting my board to itself.

![Completed Board](https://media.discordapp.net/attachments/818561579813437440/832064022169518100/PXL_20210415_012510597.jpg?width=852&height=639)

## Arduino Code
```c
/*
   Fade_WifiServer

   Example of using an Arduino wifi to trade sensor readings with another Arduino
   Adaapted by W Michelle Harris, April 2021

   Carlos Castellanos
   August 17, 2020

   -----------------------------------------------------------------------------------

   Things that you need:
   - (2) wifi-enabled Arduinos (e.g. Arduino Uno Wifi Rev 2)
   - (2) analog sensors or potentiometer

   The Arduinos run as servers and reecive the sensor data from a client (the other Arduino)
   They then use one another's sensor data to change the brightness of the LED using PWM

*/

#include <SPI.h>
#include <WiFiNINA.h>

/*
   please enter your sensitive data in the arduino_secrets.h file
*/
char ssid[] = "RIT-Legacy";       // Name of WPA2 enterprise network (unused for WPA)
char user[] = SECRET_SSID;        // WPA2 enterprise username or WPA network name
const char pass[] = SECRET_PASS;  // WPA2 enterprise user password or WPA network password
const unsigned int keyIndex = 0;  // your network key Index number (needed only for WEP)

int status = WL_IDLE_STATUS;

int wifiPort = 2390;
WiFiServer server(wifiPort);         // create a server on port wifiPort

WiFiClient clientSelf;               // will be a web client
IPAddress thatIP(###, ##, ###, ###); //ip address of other Nano to connect to (same port)

boolean alreadyConnected = false;    // whether or not the client was connected previously

const unsigned int ledPin = 9;       // the PWM pin the LED is attached to
const unsigned int sensorPin = 0;    // analog pin 0

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);

  // check the status of the wifi module
  if (WiFi.status() == WL_NO_MODULE) {
    Serial.println(F("Communication with WiFi module failed!"));
    // don't continue
    while (true);
  }

  String fv = WiFi.firmwareVersion();
  if (fv < WIFI_FIRMWARE_LATEST_VERSION) {
    Serial.println(F("Please upgrade the firmware"));
  }

  // attempt to connect to the wifi network
  while (status != WL_CONNECTED) {
    Serial.print(F("Attempting to connect to Network named: "));
    Serial.println(ssid);
    // Connect to WPA/WPA2 network.
    // If using a WEP network use WiFi.begin(ssid, keyIndex, key);
    // If using an open network use WiFi.begin(ssid);
    status = WiFi.begin(user, pass);
    //status = WiFi.beginEnterprise(ssid, user, pass);

    // wait 10 seconds for connection
    delay(10000);
  }

  Serial.println("Connected to wifi");
  Serial.print("SSID: ");
  Serial.println(WiFi.SSID()); // the SSID of the network you're connected to
  IPAddress ip = WiFi.localIP(); // this board's IP address
  Serial.print("My IP Address: ");  // Share this with your networking partner!
  Serial.println(ip);               //double check in browser as http://ip

  // start the server
  Serial.println(F("\nStarting server..."));
  server.begin();

  // start the client
  httpRequest();
}

void loop() {
  /** Server code **/
  // wait for a new client
  WiFiClient clientOutside = server.available();

  // when the client sends data, reply with data from the server
  if (clientOutside) {
    if (!alreadyConnected) {
      // clean out the input buffer
      clientOutside.flush();
      Serial.println(F("We have a new client"));
      alreadyConnected = true;
    }

    // read the analog sensor value and send to client
    int outVal = analogRead(sensorPin);
    server.println(outVal);
    Serial.print("To client: ");
    Serial.println(outVal);
    delay(5); // slight delay to keep things stable
  }

  /*** Client code **/
  // if there are incoming bytes available
  // from the outside server, read them and print them:
  String inString = "";
  while (clientSelf.available() > 0) {
    char c = clientSelf.read();
    if (c != 10) { // look for a new line ('\n' or ASCII 10)
      inString += c;
    } else {
      break; //end of line, so break out of while
    }
  }
  //If received useful value, use it to set LED value
  if (inString.length() > 0) {
    Serial.print("Received as client: ");
    Serial.println(inString);
    int pwmVal = inString.toInt() / 4; //scale down
    analogWrite(ledPin, pwmVal);
  }

  if (!clientSelf.connected()) { //try to connect again
    delay(1000);
    httpRequest();
  }
}

// this method makes a HTTP client connection to the other server:
//via https://www.arduino.cc/en/Tutorial/LibraryExamples/WebClientRepeating
void httpRequest() {
  // close any connection before send a new request.
  clientSelf.stop();

  Serial.println("\nStarting connection to outside server...");
  // if you get a connection, report back via serial:
  if (clientSelf.connect(thatIP, wifiPort)) {
    Serial.println("connected to server");
    // Make a HTTP request:
    clientSelf.println("GET / HTTP/1.1");
    clientSelf.print("Host: ");
    clientSelf.println(thatIP);

  } else {
    Serial.println("Connection to outside server failed");
  }
}
```