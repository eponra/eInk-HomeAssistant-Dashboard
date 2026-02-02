# eInk-HomeAssistant-Dashboard
###### Seeed Trmnl 7.5 DIY Kit as a HomeAssistant dashboard using esphome

##### a preview of the current state

![Medien (2)](https://github.com/user-attachments/assets/ae91de42-a886-415d-a15c-aaf82e8ab632)

# the story
Having seen a lot of other projects around the 7.5" or 10" eInk displays and, being totally honest here, deciding which to copy for my
now 6 Seeed Trmnl 7.5" OG Kits, i found that most HomeAssistant users either set their eInks up for mainly displaying 2 to 3 main topics
really large (like Clock, Weather and a calender) and are not trying to cramp it up, or using puppet or any other home-assistant-screenshot-plugin to
basically let it screenshot a specific space of HomeAssistant and let that render to 1- or 2-bit and display that.
I thought i wanted to have a few more informations on that, and also a few more functions especially along the 3 custom buttons the XIAO ESP32-S3 PLUS driver board provides.

# features
- Day and Night Cycles for the eInk: during day its black on white with a partial refresh every 10mins and a full refresh every hour, while
during nighttime (23:00-05:00) the display inverts to white on black, with a partial refresh every 30mins and a full refresh every 3 hours.
The Esp32-S3 is put into deepsleep between these intervalls. With that the display is less obtrusing during night time, and also should live >10y.
- shows current power consumption and power consumption throughout the day
- shows current solar power generation and generation throughout the day
- puts these values in relation to each other and shows the solar share as a percentage, but also uses a status bar to make this more tangible.
- shows a small list of the most important power consumers and also the state of charge of the battery of the car
- shows temperature and load of the homeassistant server (which in this case also runs a temporary nas and a SLM)
- shows the actual Weather rather large, along with a 5-day forecast with highs and lows
- shows the shoppinglist (linked to google keep)
- shows a slice of the calendar with only the next important entries
- shows battery percentage of the display (linked with an automation that pushes a note to my phone if it runs out)
- shows when the last refresh was handled (and states that this is not realtime); important for debugging
- shows the date
- uses one button for a manual refresh, one for showing a puppet-screenshot and then falling back to the normal dashboard after 15sec, and the last button
either for getting the esp-32 out of deepsleep, or for showing a second page (depending if you want to solder 3 buttons to the esp32-s3 or not, as you cant
stack commands on the 3 buttons used and they wont work for getting the esp32-s3 out of sleep AND trigger a function)

# extras
- i am also planning on designing and releasing a series of cases and case+tablet/phonestand combinations
- i am also designing a control unit for physically changing volume and brightness as well as pause/play and
next/previous for tablet&phone, so you dont have to touch or fiddle with the small buttons on the tablet/phone (especially interesting
for a setup at the workbench or kitchen maybe?), designed after the BeoLab2000 control unit
- i am also designing a screw-on-case for all the cases so you can mount an extra 1.47lcd-panel if you need real time and some realtime values

# files you will need to edit for this all to work
- your main esphome.yaml of your current device
- configuration.yaml
- display.lambda.yaml (as an include, to slim down your main esphome.yaml)
- you will also need to add a few fonts to your fonts-folder
