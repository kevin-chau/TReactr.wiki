# TReactr
A Traktor clone in React

TReactr is a javascript digital DJ mixing application built for the modern web, based on the legendary UI from Native Instrument' Traktor.

<a href="https://github.com/kevinchau321/TReactr"> GitHub </a>

<a href="https://treactr.herokuapp.com"> Heroku </a>

# To-Do:
 - [ ] HTML5 video from youtube:
 
  https://github.com/mediaelement/mediaelement/blob/master/docs/usage.md#react
 
  http://stackoverflow.com/questions/13177359/how-to-embed-youtube-videos-into-html5-video-tag
  
  http://www.mediaelementjs.com/
  
  https://github.com/mediaelement/mediaelement
 - [x] Release Map
 - [ ] User youtube link
 - [ ] Play button for soundcloud
 - [ ] Youtube video seeking
 - [x] Refactor decks with props for volume and url
  - [x] clean up redundant volume props in home route
 - [x] dotenv soundcloud API keys
   - [x] variable working client side with webpack defineplugin
   - [x] works with heroku as well through config variable.
 - [ ] Bi directional slider (for crossfader)
   - [ ] Border styling
 - [x] Update README Screenshot (4-15-2017)
 - [x] Update treactr knob
  - [ ] Fix treactr knob 0.4 error, pull in to treactr
 - [ ] Crossfade Deck A and B
   - [ ] Front-End Slider
 - [ ] TESTING THIS IS URGENT
   - [ ] Unit Tests
 - [ ] Master/ Global Unit Front-End Work
 - [ ] FX Selector Menu
 - [ ] Decks
   - [ ] Waveform
 - [ ] Load audio and play
   - Streaming:
      https://github.com/CookPete/react-player
     - [x]  http://labs.voronianski.com/react-soundplayer/
 - [ ] Audio Signal Chain
 - [ ] Youtube Playback Speed
 - [ ] Randomize youtube video from top music
 - [ ] Better volume scaling
 - [ ] Better filter scaling
 - [ ] Double click to reset sliders
 
# Future:
 - [ ] VU Meter
   -https://www.npmjs.com/package/react-volume-meter
 - [ ] MIDI mapping
 - [ ] Library
 
# Bugs:
 - [ ] Toggle buttons on mobile, sliders on mobile
 - [ ] Headphone cue svg not centered, fx # not centered
 
# Enhancements:
 - [ ] Knob +/- buttons
 - [ ] Knob Percent
 - [ ] radial gradient and shading for toggle buttons
 - [ ] gradients for all containers
 - [ ] FX unit icon
 - [ ] Enhanced Volume Slider Style (Side rails instead of border)
 - [ ] Scroll on slider elements
 
# Completed:
 - [x] Mixer labels
 - [x] Put Deck Volume Slider under knobs
 - [x] Fix heroku deploy (npm update, not yarn upgrade! 2-26-2017)
 - [x] Slider Basic Style
 - [x] Update README
 - [x] Knob Kill Toggle Buttons
 - [x] bi-directional-knobs
 - [x] Containers / organize mixer unit
 - [x] FX Unit Select Toggle Buttons (seperate mixer box)
 - [x] React component
 - [x] Style
 - [x] 1 / 2
 - [x] Key and Pan Knobs
 - [x] Headphone cue toggle button
 - [x] SVG
 - [x] size css
 - [x] fix heroku deploy, again...
    NOTE: Treactr-toggle must list loader-utils v.0.2.16 or else babel-loader will user v0.2.17, which breaks heroku deployment. This is regardless of the version of babel-loader specified. I expect that other react packages which use babel-loader will have similar problems.
 - [x] GitHub Link in Header, similar to footer. 
 - [x] Remove page not found link from footer.
 - [x] mixer state variables: headphone cue toggle, fx select, etc.
 - [x] Mirror Image mixer: using component props
 - [x] center and arrange mixer units
 - [x] grey mixer divisions + black border
 - [x] Youtube videos in deck
 - [x] Deck A and B Volume faders actually control volume