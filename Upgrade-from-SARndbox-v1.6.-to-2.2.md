_DRAFT_

#What's new in v2.2

- New gesture-based rain maker which works more reliably and without delay.
- Ability to load digital elevation models and guide users towards recreating them in the sandbox.
- Ability to save current sand surface as a digital elevation model in USGS DEM format.
- Ability to show a secondary view of the sand surface, from an arbitrary point of view, on a secondary display.
- Plus a bunch of minor improvements.

-- http://lakeviz.org/forums/topic/what-are-the-new-features-of-2-2/

-----


Assumption: we're starting with a working v1.6 sandbox, and generally familiar with building 'nix packages from source.
  
Doc Reference:http://lakeviz.org/forums/topic/installing-vrui-4-2-002-and-kinect-updates-needed/

Skip the "build-Ubuntu.sh" script, because we already have the required libraries etc. from last time.

 - Download and unpack new Kinect and Vrui packages into ~/src.
 - Build Vrui first, then Kinect (`make` and `sudo make install` for each)

-----
_**Update:** my hard drive died before I finished the upgrade process. When replaced I just started from clean Linux Mint 18 and SARndbox 2.2, so these notes are incomplete._




