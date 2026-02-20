# eInk-HomeAssistant-Dashboard
###### Seeed Trmnl 7.5 DIY Kit as a HomeAssistant dashboard using esphome

##### a preview of the current state

![Medien (2)](https://github.com/user-attachments/assets/ae91de42-a886-415d-a15c-aaf82e8ab632)

# the story
Having looked at many other projects built around the 7.5" and 10" eInk displays —and, to be totally honest, trying to decide which one to copy for my now six Seeed TRMNL 7.5" OG kits— I noticed a common pattern: most Home Assistant users either design their eInk screens to show two or three major pieces of information in a large, clean layout (like a clock, weather, or a calendar), or they use Puppet or similar screenshot-based approaches to capture a specific dashboard section, convert it to 1‑bit or 2‑bit, and display that directly.
I wanted something a bit different: more detailed information on the screen and a few extra features, all run directly on the esp32-s3, and especially making use of the three custom buttons provided by the XIAO ESP32‑S3 PLUS driver board.

# features
- Day and Night Cycles for the eInk: during day its black on white with a partial refresh every 10mins and a full refresh every hour, while
during nighttime (23:00-05:00) the display inverts to white on black, with a partial refresh every 30mins and a full refresh every 3 hours.
The Esp32-S3 is put into deepsleep between these intervalls. With that the display is less obtrusing during night time, and this together with
the optimized refresh cycles should allow this eink to function  for over 10y.
- shows current power consumption and power consumption throughout the day
- shows current solar power generation and generation throughout the day
- puts these values in relation to each other and shows the solar share as a percentage, but also uses a status bar incl grid and solar to make this more tangible.
- shows a small list of the most important power consumers and also the state of charge of the battery of the car
- shows temperature and load of the homeassistant server (which in this case also runs a temporary nas and a SLM)
- shows the actual Weather rather large, along with a 5-day forecast with highs and lows
- shows the shoppinglist (linked to google keep)
- shows a slice of the calendar with only the next important entries, not the full agenda
- shows battery percentage of the display (linked with an automation that pushes a note to my phone if it runs out)
- shows when the last refresh was handled (and states that this is not realtime); also important for debugging
- shows the date
- uses one button for a manual refresh, one for showing a puppet-screenshot and then falling back to the normal dashboard after 15sec, and the last button
either for getting the esp-32 out of deepsleep, or for showing a second page (depending if you want to solder 3 extra buttons to the esp32-s3 or not, as you cant
stack commands on the 3 buttons used and they wont work for getting the esp32-s3 out of sleep AND trigger a function)

# extras
- i’m also designing and planning to release a series of cases as well as combined case + tablet/phone‑stand setups for this
- first renders and photos here:
<img width="628" height="472" alt="grafik" src="https://github.com/user-attachments/assets/da73f25d-6894-4d3e-8a2a-f429ecae5d30"/>
<img width="628" height="472" alt="grafik" src="https://github.com/user-attachments/assets/9d9ec9a8-c39d-4588-aa16-63de655d71bc"/>
<img width="628" height="472" alt="grafik" src="https://github.com/user-attachments/assets/27b5d037-d0ac-434c-9059-fb525d3972a2"/>

- i’m currently working on a physical control unit for adjusting volume and brightness, plus play/pause and next/previous track controls for tablets and phones—so you don’t have to fiddle with tiny on‑device buttons. This is especially useful for setups at a workbench or in the kitche—the design is inspired by the BeoLab 2000 control unit
- i’m additionally designing a screw‑on expansion case for all my 7.5" enclosures, allowing you to mount an extra 1.47" LCD panel if you need real‑time metrics or other fast‑updating values

# files & folders you will need to edit
- your main esphome.yaml
- configuration.yaml
- display.lambda.yaml (included separately to keep your main esphome.yaml clean)
- your fonts directory (you’ll need to add a few additional font files)
