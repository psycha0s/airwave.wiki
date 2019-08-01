Welcome to the airwave wiki!


What if my favorite plugin doesn't work? - Try install the following:
------------------------------
winetricks vcrun6sp6

winetricks vcrun2013

winetricks vcrun2015

winetricks wininet

winetricks gdiplus



Confirmed working:
------------------------------
AudioRealism ABL 2.x, ABL 3.x  (activation on ABL 2.x seems not be working)

Bram@Smartelectronx S(m)exoscope

Celemony Melodyne 2.1.0

IK Multimedia SampleTank 2.5, 3, 4, 4 SE

iZotope Ozone 3.15b  (trial/demo mode is working, activation fails due to empty "challenge" string)

Magnus@Smartelectronx Ambience VST

Nexus 2.7.3 (plugin working but there are eLicenser / USB dongle issues. If you have a Nexus 2 version that does't require USB dongle/eLicenser it works)

LinPlug Albino 3.22 (run "winetricks gdiplus" to make plugin GUI work, activation GUI always works)

LuquidSonics ReverbateLE

ReFX quadraSID

Sugar-Bytes Effectrix

Sylenth1 (no d2d1.dll override required. md5sum d2d1.dll: e2c03c1220f4b5bbfa631a03fb125ffc)

Synapse Audio DUNE 1.4 (some GUI flickering, but works)

Tunefish 4

Voxengo SPAN, MSED, Latency Delay, ...


Not working:
------------------------------
RNDigital Inspector XL (IXL) 

KORG Legacy M1 VSTi (problems with activation tool, might be working when manually putting ~/.wine/drive_c/ProgramData/KORG/Collection/CP/licenses.txt)

