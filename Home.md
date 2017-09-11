Welcome to the moodLabVisuals wiki!

# QUICKSTART

Open up /view/tanks and create new ones using copy / paste (some internal checks done now to verify exports correct)

# TIPS

The MoodLab custom parameters for a tank are exporting OSC CHOPS by default but there is an EXPORT button at the top of the parameter panel that will switch all OSC driven parameters to constants. This makes it easy to do quick tests without forgotting to reconnect all - just click EXPORT and watch everything go green again when done.

# FREQUENTLY ASKED QUESTIONS

## Record OSC data from Max

* Connect to Max on LAN
* Start transmitting OSC data on port 9000
* Open recorder.toe
* PRESS /project1/OSC_ACTIVE button 
* Check /project1/oscin1 parameters to confirm Active = On
* After 60secs, right click on /project1/trail1 and Save Channels to data/<YYYYMMDD>.bclip

(note you can do this in /controller/network in moodlab.toe as well once confident)

## Playback OSC data from Max

* Drop filein and timeline CHOPs (see recorder.toe for sample)

(note you can do this in /controller/network in moodlab.toe as well once confident)

