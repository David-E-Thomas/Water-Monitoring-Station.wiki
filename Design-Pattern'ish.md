# Getting the architecture approach right (whatever 'right' means)

Design Patterns feel a bit lazy to me, you go and find something that sounds sexy like 'Model Controller View' or my favorite 'singleton' (seriously a pattern that states one thing equals one thing - wow) and then say 'yep I've done a design'.

Good design always requires a deeper understanding of what is possible and the tradeoffs in creating something that will work efficiently.

Thinking about what I wanted to achieve with the weather station (multiple sensors on one ESP32), the architecture looked less than obvious as I browsed the code contributions from other people.

This stumped me for a while as there are lots of ways to program the ESP32 - ESP-IDF, Arduino, Mongoose, the obscure Lua and more.  Most of these are attempts at simplifying the task of programming a device by abstracting the hardware with ever more layers.

Arduino seems great for prototyping, but I could easily imagine running out of enough depth in capability and then having to fight the system.

Mongoose extends the ESP32 based system with lots of higher functionality - it feels a bit like a swiss-army knife, one of everything...

Lua looked very interesting as it took an event-driven approach, but the learning overhead seemed high.

In the end, I decided to go for a straight ESP-IDF on FreeRTOS - simple and a good way to learn the underlying systems.  This leaves two things to learn - the IDF's build environment and libraries, and FreeRTOS's kernel.

Looking at languages, I ruled out Python (I don't need speedy coding) and C++ (I don't need reuse).  This left C - nice and straight forward, allowing me to easily get to the underlying hardware implementation. 

The design problem, at its heart, is a need to wrangle a bunch of sensors that use time-sensitive wire-based protocols, on a resource-constrained device.

Even when you look at examples, everyone seems to have a different way of setting up their projects and code.

## Back to basics

I have a few things I think are important - self-imposed constraints...

* My sensors are mostly passive, but the flow sensor is active.  I don't know when the flow sensor will trigger, but when it does I need to monitor relatively slow pulses for a long time
* The passive sensors use a wire protocol which is time-sensitive.  When a reading is happening, interrupts may cause data loss and corruption.  This could make restarting the protocol messy
* I wanted to package all senors and ESP32 into one water-proof box that I can mount on our tanks
* The unit needed to connect to Openhab in a simple way that I could update it without having to rewrite Openhab rules (I'd already settled on MQTT for this).

Most ESP32 programming efforts are built around a monolithic process-oriented approach - initialize everything, loop forever and periodically do something.  Simple at first, diabolically complex as I add more functionality.

I needed to better understand what could be achieved in interfacing the sensors.

## Hardware Pulse Monitoring for the Flow Meter
The ESP32 has some neat hardware capabilities for monitoring pulses (pulse counter registers), which led me to think about an event/interrupt-driven approach.  Push responsibility for all communications into hardware and wait for the callbacks.

For the flow sensor, there are some great examples of code - thanks to Ricardo Brandao for his programonauta/pulse-counter example repo and Sebastian Kraus for his excellent flow meter calibration library sekdiy/FlowMeter repo.

Using a combination of these two seemed like the right approach for this sensor.  Of course, I'd need to rewrite sekdiy's library into C (not too hard) and I'd need to explore Ricardo's use of tasks further.

## DHT22 Sensor
When I explored similar support for my DHT22 sensor, it became clear that more complex wire-based protocols aren't supported as well as pulse counting.  A good example of interfacing DHT22 can be found in Andrey-m's DHT22-lib-for-esp-idf repo on Github.

This implementation requires a task to sit in tight loops, counting microseconds until something changes, then delay for precise amounts of time between pulses.  The whole approach seemed a bit fragile and I was sure there must be a better way.

Eventually, I found David Antliff's esp32-freqcount implementation (repo).  This is a really elegant approach to using the hardware to calculate the duration of a pulse, triggering callbacks (nice work David!).

David's approach is to use the inbuilt RMT oscillator to generate a predictable waveform, then feed this back into the pulse counter hardware.  Then the input from the DHT22 would be used to inhibit the counting (there's an input channel for this).   The input of the DHT22 would cause the pulse counter to count RMT oscillations only for as long as the DHT22 input was high - a really neat approach and one that doesn't require tasks to sit in tight loops.

Sadly for me, the ESP32 only has two pulse counters and I need one for each of the five sensors (DHT22, 2x tank ultrasounds, and the flow meter sensors).  Back to the drawing board.

## Lightbulb
The light-bulb moment happened when I realized that the ESP32's multiple cores promote the use of independent tasks to monitor each sensor.  Basically, the architecture is a set of independent FreeRTOS tasks, one for each sensor and one for MQTT message processing, coordinated via a queue of events. 

Each task runs at the pace it wants for the individual sensor, with results added to the queue for processing by the MQTT task.

The trick is to balance priorities of the tasks so that they don't interfere with each other or the background system tasks running wifi and MQTT.  I may also have to setup Mutex flags to stop some sensor processes running if time-critical pieces of code need a free run.

There are a few more issues that still need to be explored:

* Need to understand how FreeRTOS prioritizes system tasks.  I want my tasks to run as high-priority occasionally, but not if I miss network interrupts (though I suspect system tasks run on one core, while the other is left for application tasks)
* I may need to use Mutex flags to control some aspects of when tasks run (particularly discretionary activity like deciding when to read the temperature) - I'll need to understand how this works
* The ESP32 doesn't automatically support local date/time and you need to pull the current date from somewhere (at this stage I'm looking to use NTP)
* Logging of errors is a bit vague in Openhab.  Basically, if you have an error on the ESP32, what do you do with it.  Openhab lacks a clear error handling approach, so I'm going to have to come up with one
* I'd like to do remote updates to the software, so I'm going to have to explore Over The Air (OTA) support.  I believe this is well understood, but I'm not sure how to build it into my software management approach
* Security is becoming more important as hacker bots get better at probing unsecured networks - I need to make sure my IOT devices are secured as much as possible
