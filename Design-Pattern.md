# Getting the architecture approach right

This stumped me for a while as there are lots of ways to program the ESP32 - IDF, Arduino, Mongoose and more.

Even when you look at examples, everyone seems to have a different approach to setting up their projects and code.

I have a few things I think are important:

* My sensors are mostly passive, but the flow sensor is active.  I don't know when the flow sensor will trigger
* The passive sensors use a wire protocol which is time-sensitive.  When a reading is happening, interrupts may cause data loss
* I wanted to package all senors into one unit, rather than have multiple ESP32s
* The unit needed to connect to Openhab in a way that I could update it without having to rewrite Openhab rules

I investigated frameworks like Arduino and Mongoose, which seem great when getting started, but would soon constrain me too much.  I decided to go with ESP-IDF, which exposes the Freertos APIs.

Looking at C++, I think this gets in the road of low-level programming (I'm more of a C hacker) - for me there's very little reuse required in the code, so C++ didn't give me much of an advantage.  Equally, Python doesn't help all that much - it's not about the expressive power of the language, more about getting to the lower level APIs as efficiently as possible.  C seemed like the right place to start.

The light-bulb moment happened when I realized that the ESP32's multiple cores promote the use of independent tasks to monitor each sensor.  Basically, the architecture is a set of independent tasks, one for each sensor and one for MQTT, coordinated via a queue of events.

Each task runs at the pace it wants for the individual sensor, with results added to the queue for processing by the MQTT task.

There are a few more issues that still need to be explored:

* The ESP32 doesn't automatically support local date/time and you need to pull the current date from somewhere (at this stage I'm looking to use NTP)
* Logging of errors is a bit vague in Openhab.  Basically, if you have an error on the ESP32, what do you do with it.  Openhab lacks a clear error handling approach, so I'm going to have to come up with one
* I'd like to do remote updates to the software, so I'm going to have to explore Over The Air (OTA) support.  I believe this is well understood, but I'm not sure how to build it into my software management approach
