# Welcome to the SamdAudioSD wiki!

== Introduction ==
In the Player.ino file you will see an example that covers all relevant functions and procedures related to this library.  If you are not using a Class D amplifier with the Shutdown Pin (SD) then comment out the lines of code related to 'selectShutdownPin(shutdownPin)' and 'setShutdownPinState(pinState)' to avoid unintended behavior.  A video and picture filled, fun fantastic tutorial is coming soon!

== Available Functions ==
    void selectShutdownPin(uint8_t shutdownPin);
        // select the pin to control amplifiers that contain shutdown pins (SD)
        
    void setShutdownPinState(bool pinState);
        // change the state of the shutdown pin of an amplifier
        
    void setShutdownPinState(bool pinState, bool muteAudio);
        // change the state of the shutdown pin of an amplifier while setting mute flag
        
    void selectDACPin(uint8_t audioOutputPin);
        // select the audio output pin on the microcontroller4
        
    void selectDigitalPotPin(uint8_t DigitalPotPin);
        // select the digital potentiometer pin on the microcontroller
    
    setBlocking(bool blockFlag);
        // enable or disable blocking mode to prevent code execution play() until audio track finishes, disabled by default
        
    void begin(uint32_t sampleRate, uint8_t numOfChannels, uint16_t audio_buffer_size); 
        // initates audio player. variables required are sample rate, number of channels to use, and audio buffer size
        
    void play(const char *fname, uint8_t channel);
        // to play a single track, used when multiple channels are necessary
        
    void play(const char *fname);
        // to play a single track, used when multiple channels are not necessary
        
    void stopChannel(uint8_t c);
        // called to stop a specific audio channel
        
    void loopChannel(uint8_t c, bool loopEnable);
        // sets a specific channel to be looped until stopped

    bool isPlaying(uint8_t c);
        // check to see if selected channel is playing
        
    void setGain(uint8_t v);
        // set initial volume, default set to 4 (shouldn't need if using hardware gain control)
        
    void gainUp();
        // increase volume (shouldn't need if using hardware gain control)
        
    void gainDown();
        // increase volume (shouldn't need if using hardware gain control)
        
    void setVolume(uint8_t v);
       // move the wiper of the digital potentiometer to the selected value from 0 to 100 (scaled to 0-255) (note, if using other SPI devices all pins will have to be set high first)
    
    void volumeUp();
        // decrement the wiper of the digital potentiometer by one (note, if using other SPI devices all pins will have to be set high first)
    
    void volumeDown();
        // increment the wiper of the digital potentiometer by one (note, if using other SPI devices all pins will have to be set high first)

    void end();
        // called to manually stop the audio player


Let me know if you liked my library or if you'd like to contribute!