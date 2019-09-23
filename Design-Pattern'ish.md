# Getting the architecture approach right (whatever 'right' means)

Design Patterns feel a bit lazy to me, you go and find something that sounds sexy like 'Model Controller View' or my favorite 'singleton' (seriously a pattern that states one thing equals one thing - wow) and then say 'yep I've done a design'.

Thinking about what I wanted to achieve with the weather station (multiple sensors on one ESP32), the architecture looked less than obvious as I browsed the code contributions from other people.

This stumped me for a while as there are lots of ways to program the ESP32 - ESP-IDF, Arduino, Mongoose, the obscure Lua and more.  Most of these are attempts at simplifying the task of programming the device by abstracting the hardware with ever more layers.

Arduino seems great for prototyping, but I could easily imagine running out of depth.

Mongoose extends the ESP32 based system with lots of higher functionality - it feels a bit like a swiss-army knife, one of everything...

Lua looked very interesting as it took an event-driven approach, but the learning overhead seemed high.

In the end, I decided to go for a straight ESP-IDF on FreeRTOS - simple and a good way to learn the underlying systems.  This leaves two things to learn - the IDF's build environment and libraries, and FreeRTOS's kernel.

Looking at languages, I ruled out Python (I don't need speedy coding) and C++ (I don't need reuse).  This left C - nice and straight forward, allowing me to easily get to the underlying hardware. 

The problem, at its heart, is a need to wrangle a bunch of sensors that use time-sensitive wire-based protocols, on a resource-constrained device.

Even when you look at examples, everyone seems to have a different way of setting up their projects and code.

## Back to basics

I have a few things I think are important - self-imposed constraints...

* My sensors are mostly passive, but the flow sensor is active.  I don't know when the flow sensor will trigger, but when it does I need to monitor relatively slow pulses for a long time
* The passive sensors use a wire protocol which is time-sensitive.  When a reading is happening, interrupts may cause data loss and corruption.  This could make restarting the protocol messy
* I wanted to package all senors into one unit, rather than have multiple ESP32s (I'm cheap)
* The unit needed to connect to Openhab in a way that I could update it without having to rewrite Openhab rules

Most ESP32 programming efforts are built around a monolithic process-oriented approach - initialize everything, loop forever and periodically do something.  Simple at first, diabolically complex as I add more functionality.

I needed to better understand what could be achieved in interfacing the sensors.

## Hardware Pulse Monitoring for the Flow Meter
The ESP32 has some neat hardware capabilities for monitoring pulses (pulse counter registers), which led me to think about an event/interrupt-driven approach.  Push responsibility for all communications into hardware and wait for the callbacks.

For the flow sensor, there are some great examples of code - thanks to Ricardo Brandao for his programonauta/pulse-counter example repo and Sebastian Kraus for his excellent flow meter calibration library sekdiy/FlowMeter repo.

Using a combination of these two seemed like the right approach for this sensor.  Of course, I'd need to rewrite sekdiy's library into C (not too hard) and I'd need to explore Ricardo's use of tasks further.

## DHT22 sensor

When I explored similar support for my DHT22 sensor, it became clear that more complex wire-based protocols aren't supported as well.  A good example of interfacing DHT22 can be found in Andrey-m's DHT22-lib-for-esp-idf repo on Github.



The light-bulb moment happened when I realized that the ESP32's multiple cores promote the use of independent tasks to monitor each sensor.  Basically, the architecture is a set of independent tasks, one for each sensor and one for MQTT, coordinated via a queue of events.

Each task runs at the pace it wants for the individual sensor, with results added to the queue for processing by the MQTT task.

There are a few more issues that still need to be explored:

* The ESP32 doesn't automatically support local date/time and you need to pull the current date from somewhere (at this stage I'm looking to use NTP)
* Logging of errors is a bit vague in Openhab.  Basically, if you have an error on the ESP32, what do you do with it.  Openhab lacks a clear error handling approach, so I'm going to have to come up with one
* I'd like to do remote updates to the software, so I'm going to have to explore Over The Air (OTA) support.  I believe this is well understood, but I'm not sure how to build it into my software management approach
* Security is becoming more important as hacker bots get better at probing unsecured networks - I need to make sure my IOT devices are secured as much as possible
