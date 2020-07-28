# Using ThatChord's Settings file

The instrument that ThatChord finds chord diagrams for is customisable almost exclusively through its settings file: `settings.py`, in the main folder. This file also contains settings regarding how input and output is handled. This wiki page will cover:

* How to change your settings
* How to customise your instrument
* How to change input and output format
* How to change the graphical parameters of the output

## How to change your settings

All editing of settings takes place in the `settings.py` file. To open the settings file, navigate to your ThatChord folder and open `settings.py` in edit mode. Alternatively, you can run ThatChord and when prompted for a chord, type "SETTINGS". This will open the file with your computer's default application.

Most of the settings that can be changed in `settings.py` are strings containing only capital letters. For example, the default instrument when you download ThatChord is ukulele, indicated by the following line of the file:
```
instrument_preset = "UKULELE"
```
if you wish to change the value of the instrument preset, change the content of the quotation marks to another valid value. For example, guitar can be obtained by changing the above line to:
```
instrument_preset = "GUITAR"
```
and saving your changes.

For some settings elements, entering an unrecognised value will create an error. This is the case, for example, if you write:
```
input_type = "SOMEGARBAGE"
```
and save your changes.

For other settings elements, entering an unrecognised value simply means that rather than using a preset, the custom values underneath are used instead. For example, you can choose guitar as your ranking preset by doing:
```
ranking_preset = "GUITAR"
```
And all this does behind the scenes is set the value of the variable `ranks` to be `[3, 0, 3, 1, 0, 5, 2, 5, 8]`: a list of ranking weights which happens to work well for guitar chords. This avoids you having to type out a long and difficult-to-remember list of numbers every time you want to change instruments. However, if you want to choose a custom list of ranks rather than using a preset, simply set the preset value to something which is not recognised - for example, "CUSTOM" - and then choose your ranks just underneath. For example, you could do:
```
# CHOOSE YOUR RANKING COEFFICIENT PRESET HERE, OR SET TO EMPTY TO USE SETTINGS
# UNDERNEATH.
# --------------------------------------------------------------------------- #
ranking_preset = "SOMEGARBAGE"
# --------------------------------------------------------------------------- #

# If the preset is unrecognised, the following coefficients are used.
ranks = [8, 0, 1, 2, 5, 2, 9, 2, 4]
```
and the result will be that your custom list of ranks will be used.

Similarly, entering an unrecognised preset name for `instrument_preset` will instead use the custom-defined values of `tuning`, `nfrets`, `nmute`, `important`, `order`, `left` and `stringstarts` defined below it.

## How to customise your instrument

A number of instrument presets are available in `settings.py` which automatically set your instrument's tuning, number of frets, handedness, and a few other technical properties. A full list of recognised presets (this may not be fully up to date) is below. As you may guess, I am mostly knowledgeable in ukulele. Pull requests to ThatChord's repo which will add guitar presets are much appreciated.
```
UKULELE                           (soprano ukulele)
UKULELE-D                         (soprano, D tuning)
UKULELE-CONCERT
UKULELE-CONCERT-LINEAR            (concert uke, low G string)
UKULELE-TENOR
UKULELE-TENOR-LINEAR              (tenor uke, low G string)
UKULELE-TENOR-CHICAGO             (tenor uke, DGBE tuning)
UKULELE-TENOR-CHICAGO-LINEAR      (tenor uke, DGBE tuning, low D)
UKULELE-BARITONE                  (baritone uke, GCEA tuning, high G)
UKULELE-BARITONE-LINEAR           (baritone uke, GCEA tuning, low G)
UKULELE-BARITONE-CHICAGO          (baritone uke, DGBE tuning, high D)
UKULELE-BARITONE-CHICAGO-LINEAR   (baritone uke, DGBE tuning, high D)

GUITAR

BANJO                             (GDGBD, leftmost string starts at 5th fret)

SAZ                               (DGA tuning)
```