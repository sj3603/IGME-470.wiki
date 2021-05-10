# Project 3 - Galaxy Player
![Fritzing Diagram](https://media.discordapp.net/attachments/819355127998709802/841431780141170708/GalaxyPlayer.png?width=960&height=275)

## Team Members
Sijal Jaradat

[Isaac Mcnutt](https://isaac-mcnutt-imge470-pcomp.blogspot.com/2021/03/project-2-listen.html)

[Michael Ogunwale](https://rubberduckkie.tumblr.com/post/646969260702416896/listening-project-2)

## Goal
The goal of this project was to convert a cassette tape into an audio player controller.

[Demo Video](https://youtu.be/VH5nH6F7H7k)

## Summary
To complete this project we needed to do several different things. First, we needed to identify how we were going to convert the cassette tape into a controller. We concluded that we could use a capacitive sensor along with a play pause button, and the spinny wheels on the cassette tape as the volume controller. We concluded this because when a person picks up a raw cassette tape, they will typically slide their fingers on the stickers and spin the wheels.

## Narrative
As a whole, the project was fairly easy to complete as there were only a few tasks. It had been a little while since we learned how to make capacitive sensors in class, so we needed to relearn that. Something else to note is that the capacitive sensor and rotation sensor was going to serve different roles at the start of the project, however, due to limitations in our experience and knowledge we needed to convert to more obvious roles, rather than the more complicated and ultimately impossible previous. We ran into a couple of problems with the capacitive sensor in that it would trigger even if it was not overcoming the threshold. However, that was a pretty simple solution in that we just needed to change things from public to private. Ultimately we were able to complete a pretty cool version of the project. In the future, it might be interesting to see if we can completely contain the controller into the cassette tape rather than just inside a box the cassette tape is on.

## Images
![Unity Setup](https://media.discordapp.net/attachments/819355127998709802/841411561188098128/Screenshot_4.png?width=902&height=405)
![Bare Board](https://media.discordapp.net/attachments/819355127998709802/841418841438814228/PXL_20210510_205625146.jpg?width=852&height=639)
![Arduino Setup](https://media.discordapp.net/attachments/819355127998709802/841418996518748200/PXL_20210510_205829289.jpg?width=479&height=638)
![Cassette](https://media.discordapp.net/attachments/819355127998709802/841418997350400060/PXL_20210510_205817409.jpg?width=479&height=638)
![Completed Setup](https://media.discordapp.net/attachments/819355127998709802/841419685802410014/PXL_20210510_210117542.jpg?width=479&height=638)

## Arduino Code
```c
// CapacitiveSensor - Version: Latest 
#include <CapacitiveSensor.h>

// constants won't change. They're used here to set pin numbers:
const int rotationSensor = 14;       // the pin number of the rotation sensor
const int cap0 = 9;
const int cap1 = 7;
CapacitiveSensor cs_9_7 = CapacitiveSensor(cap0,cap1); 

int rotation = 0;
int cap = 0;

void setup() {
  // put your setup code here, to run once:

  // initialize the sensor pins as an inputs:
  pinMode(rotationSensor, INPUT);

  Serial.begin(9600);
}

void loop() {
  // put your main code here, to run repeatedly:
  rotation = analogRead(rotationSensor);
  long capIn =  cs_9_7.capacitiveSensor(30);

  //Serial.flush();
  Serial.print(rotation);
  Serial.print(", ");
  Serial.print(capIn);
  delay(500);
}
```

## Unity Code
```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;
using System.IO.Ports;
using TMPro;

public class GalaxyManager : MonoBehaviour
{
    [Header("UI")]
    [SerializeField] AudioClip[] trackList;
    private AudioSource audioSource;
    [SerializeField] AudioSettings audioSettings;
    [SerializeField] TextMeshProUGUI currentSong;
    [SerializeField] TextMeshProUGUI timeStamp;
    [SerializeField] Sprite playSprite;
    [SerializeField] Sprite pauseSprite;
    [SerializeField] Image playPause;
    [SerializeField] Image volumeSlider;

    [Header("Serial")]
    public string portName = "COM3";
    public int baud = 9600;
    SerialPort stream;

    [Header("Settings: ")]
    //public int rotationThreshold = 100;
    private int capacitiveThreshold = 30000;
    public float pressTime = 1f;
    private float pressTimer;
    private int currentRot;
    private bool paused;
    private int position;
    private int rotationMax = 1023;

    // Start is called before the first frame update
    void Start()
    {
        stream = new SerialPort(portName, baud);
        stream.ReadTimeout = 500;
        stream.Open();
        paused = false;
        audioSource = gameObject.GetComponent<AudioSource>();
        position = 0;
    }

    // Update is called once per frame
    void Update()
    {
        audioSource.clip = trackList[position];

        string input = stream.ReadLine();
        Debug.Log(input);
        string[] values = input.Split(',');
        Debug.Log(values[0] + "|" + values[1]);
        int rotationIn = int.Parse(values[0]);
        int capacitivePlayPause = int.Parse(values[1]);

        volumeSlider.fillAmount = ((float)rotationIn / rotationMax);
        audioSource.volume = volumeSlider.fillAmount;

        if (capacitivePlayPause > capacitiveThreshold)
        {
            if (pressTimer <= 0)
            {
                paused = !paused;
                pressTimer = pressTime;

                if (paused)
                {
                    audioSource.Pause();
                    playPause.sprite = pauseSprite;
                }
                else if (!paused)
                {
                    audioSource.Play();
                    playPause.sprite = playSprite;
                }
            }
        }
```