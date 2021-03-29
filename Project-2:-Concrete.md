# Project 2 - Concrete
![Fritzing Diagram](https://cdn.discordapp.com/attachments/819355127998709802/826147736255987752/Project2_bb.png)

## Team Members
Sijal Jaradat

[Isaac Mcnutt](https://isaac-mcnutt-imge470-pcomp.blogspot.com/2021/03/project-2-listen.html)

[Michael Ogunwale](https://rubberduckkie.tumblr.com/post/646969260702416896/listening-project-2)

## Goal
For this project, the goal we had in mind was pretty clear from the start. We wanted to use the sensors in a way that created a dynamic experience depending on the environment, to show a kind of juxtaposition between the chaotic and the peaceful. This is where the idea of nature vs urban came from, and what pushed us towards a forest/city comparison.

## Process & Discoveries
This project was an interesting one to tackle as we initially had a very different goal in mind. We initially planned on utilizing the vibration and sound sensors, with the ambient light sensor taking a back seat as an optional extra. The vibration would cause the scene to shake, while the sound would determine which environment was active (city or forest). Upon further inspection, we found that the vibration sensor was digital and not analog, making it more difficult to have a variable reading that would come out more smoothly. Because of this, we chose to forgo the vibration sensor and swap it out for the ambient light sensor. Our final scene was much different from our initial. Initially, An image of each environment existed, with the sound determining which image was lit up by a spotlight. The ambient light sensor would then determine the noise activity for each environment (e.g. more light = you can hear a river running or cars honking, less light = you just hear the trees blowing and the footsteps of people). We ended up deciding to tweak the scene, shifting from simple images to small scale dioramas. The sound sensors function stayed the same, shifting between each environment, but the light sensors purpose shifted towards showing either a day or night version of each environment.

![Completed Board](https://cdn.discordapp.com/attachments/819355127998709802/826148183835017256/PXL_20210329_060138099.jpg?width=600&height=450)
![Unity Scene](https://cdn.discordapp.com/attachments/819355127998709802/825973468867854386/PXL_20210329_060207660.jpg?width=600&height=450)
### [Demonstration Video](https://youtu.be/DwKLiB85kZ0)

## Things Learned
This project felt a lot easier to grasp compared to the last, especially in a team. Most of what we needed to know had been taught in depth in class so we knew most of what we needed to do, but we did learn that Arduino Serial out and sensors aren't perfect. Relying on nonstop & constant readings from sensors is difficult, and our code needed to be tweaked on account of a flickering issue with our sound sensor, causing the city and forest to flicker back and forth repeatedly. It was a simple fix, implementing a delay on the unity end of the code when reading in the values from the serial.

## Conclusion
I'm really proud of what me and my team accomplished. Compared to the last project, the tools and equipment available to supplement the project made it feel leagues better in terms of scope and quality from the last. It feels like we were able to craft an immersive and truly dynamic experience that anyone could process and understand, as opposed to my last project requiring you to know Morse Code as a baseline. At the end of the day, I feel as though anyone could experience our project and go, "I get that!", and that makes all the difference.

## Arduino Code
```c
// constants won't change. They're used here to set pin numbers:
const int vibrationSensor = 8;       // the pin number of the vibration sensor (digital) (currently unused)
const int soundSensor = 15;          // the pin number of the sound sensor (analog)            //D15 = A1
const int ambientLightSensor = 16;   // the pin number of the ambient light sensor (analog)    //D16 = A2

int soundIn = 0;
int lightIn = 0;

void setup() {
  // put your setup code here, to run once:

  // initialize the sensor pins as an inputs:
  //pinMode(vibrationSensor, INPUT);
  pinMode(soundSensor, INPUT);
  pinMode(ambientLightSensor, INPUT);

  Serial.begin(9600);
}

void loop() {
  // put your main code here, to run repeatedly:
  soundIn = analogRead(soundSensor);
  lightIn = analogRead(ambientLightSensor);

  //Serial.flush();
  Serial.print(soundIn);
  Serial.print(",");
  Serial.println(lightIn);
  delay(500);
}
```

## Unity Code
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using System.IO.Ports;

public class PoeticDiorama : MonoBehaviour
{
    [Header("Game Objects")]
    public GameObject city;
    public GameObject cityAmbient;
    public GameObject cityAmbientDay;
    public GameObject dayCity;
    public GameObject nightCity;
    public GameObject forest;
    public GameObject forestAmbient;
    public GameObject forestAmbientDay;
    public GameObject dayForest;
    public GameObject nightForest;

    [Header("Serial")]
    public string portName = "COM3";
    public int baud = 9600;
    SerialPort stream;

    [Header("Settings: ")]
    public int volumeThreshold = 100;
    public int lightThreshold = 100;
    public float quiteTime = 1f;

    private float quiteTimer;

    // Start is called before the first frame update
    void Start()
    {
        stream = new SerialPort(portName, baud);
        stream.ReadTimeout = 500;
        stream.Open();
    }

    // Update is called once per frame
    void Update()
    {
        string input = stream.ReadLine();
        Debug.Log(input);
        string[] values = input.Split(',');
        Debug.Log(values[0] + "|" + values[1]);
        int volume = int.Parse(values[0]);
        int ambientLight = int.Parse(values[1]);

        if (volume >= volumeThreshold)
        {
            forest.SetActive(false);
            city.SetActive(true);
            forestAmbient.SetActive(false);
            cityAmbient.SetActive(true);

            quiteTimer = quiteTime;
        }
        else
        {
            if (quiteTimer <= 0)
            {
                forest.SetActive(true);
                city.SetActive(false);
                forestAmbient.SetActive(true);
                cityAmbient.SetActive(false);
            }

            quiteTimer -= Time.deltaTime;
        }

        if (ambientLight >= lightThreshold)
        {
            dayCity.SetActive(true);
            dayForest.SetActive(true);
            cityAmbientDay.SetActive(true);
            forestAmbientDay.SetActive(true);
            nightCity.SetActive(false);
            nightForest.SetActive(false);
        }
        else
        {
            dayCity.SetActive(false);
            dayForest.SetActive(false);
            cityAmbientDay.SetActive(false);
            forestAmbientDay.SetActive(false);
            nightCity.SetActive(true);
            nightForest.SetActive(true);

        }
    }
}
```