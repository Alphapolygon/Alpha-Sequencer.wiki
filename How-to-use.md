​📖 ALPHA Sequencer: DAW Setup & Routing Guide


​Welcome to the ALPHA Sequencer setup guide!
​Because ALPHA Sequencer is a MIDI Generator and does not produce its own audio, you cannot simply drop it onto a track and hear sound. Instead, you need to route the MIDI notes it creates into another track that contains a synthesizer or drum machine.
​This guide will show you how to configure the hardware and route the MIDI in Ableton Live, FL Studio, and REAPER.


​🎹 1. Hardware Setup (Arturia MiniLab 3)
​ALPHA Sequencer features a custom, seamless hardware integration with the Arturia MiniLab 3.
​CRITICAL WINDOWS STEP: On Windows, MIDI ports can only be used by one application at a time. If your DAW is using the MiniLab 3, ALPHA Sequencer cannot connect to it.
​Open your DAW's MIDI Preferences.
​Find the MiniLab 3 in the Input/Output list.
​Disable/Uncheck it. (ALPHA Sequencer will connect to the controller directly behind the DAW's back).
​The "Takeover" System:
If you are using multiple instances of ALPHA Sequencer in a single project, they share the physical controller. To send your MiniLab 3's focus to a specific sequencer, simply click anywhere inside that ALPHA Sequencer's plugin window. The physical pads and knobs will instantly snap to match that instance.


​🟢 2. Ableton Live (11 & 12)
​Ableton Live makes routing MIDI between tracks very straightforward.
​Basic Single-Synth Setup
​Create a new MIDI track (Track 1) and load ALPHA Sequencer onto it.
​Create a second MIDI track (Track 2) and load your target instrument (e.g., Serum, Vital, or a Drum Rack).
​On Track 2, locate the MIDI From dropdown in the I/O section (press CTRL+Alt+I if you don't see it).
​In the top dropdown, select Track 1 (ALPHA Sequencer).
​In the second dropdown directly below it, select ALPHA Sequencer.
​Set Track 2's Monitor switch to "In" (or arm the track to record).
​Hit Play in Ableton. ALPHA Sequencer will now trigger Track 2!
​Multi-Channel Setup (Polyrhythms to different synths)
​ALPHA Sequencer can output 16 different MIDI channels simultaneously.
​To route Track 1 of ALPHA to a Bass synth, and Track 2 to a Lead synth, repeat the steps above but change the third dropdown under "MIDI From" from Post FX to the specific MIDI Channel (e.g., 1-ALPHA Sequencer, 2-ALPHA Sequencer).


​🥭 3. FL Studio (21+)
​FL Studio uses a "MIDI Port" system to pass data between plugins inside the wrapper.
​Routing the Sequencer
​Open the Channel Rack and load ALPHA Sequencer.
​Click the Gear Icon ⚙️ at the top of the ALPHA Sequencer plugin window to open the Wrapper Settings.
​Click the Plugin interface (Plug/Gear icon) tab.
​Look for the MIDI Output Port setting. Click and drag the screen to assign it to a port number (e.g., Port 10).
​Load your target synthesizer into the Channel Rack.
​Open your target synthesizer's Wrapper Settings ⚙️.
​Set its MIDI Input Port to match the exact same number (Port 10).
​Hit Play in FL Studio. The ALPHA Sequencer will now trigger your synthesizer.
​Note for Multi-Channel routing in FL Studio: To route different ALPHA tracks to different synths, you will need to use Patcher or load multiple target synths and assign them to specific color-mapped MIDI channels using FL Studio's native MIDI routing tools.


​🔪 4. REAPER
​REAPER's track architecture doesn't differentiate between Audio and MIDI, making it incredibly flexible for plugins like ALPHA.
​Setup & Routing
​Create a new track and add ALPHA Sequencer to its FX chain.
​Create a second track and add your target Virtual Instrument (VSTi).
​Open the Mixer or Track panel. Click and hold the ROUTE button on the ALPHA Sequencer track.
​Drag and drop your mouse over to the target instrument track. A routing window will pop up.
​In the routing window, ensure Audio is set to None (since ALPHA produces no audio).
​Ensure MIDI is set to All -> All (or select a specific channel if you are splitting the ALPHA tracks).
​Ensure your target instrument track is armed or monitoring is turned on.
​Hit Spacebar to play!


​🚑 Troubleshooting
​Q: The sequencer is playing, but I don't hear anything!
​A: Check your DAW's routing. Ensure the receiving track's monitoring is set to "IN" or the track is Record-Armed. Double-check that your synth is listening to the correct MIDI channel that ALPHA is transmitting on.

​Q: My MiniLab 3 LEDs aren't lighting up / The knobs do nothing.
​A: On Windows, you must disable the MiniLab 3 in your DAW's global MIDI settings. If the DAW locks the port, ALPHA Sequencer is permanently blocked from talking to the hardware.

​Q: How do I export the MIDI to my DAW?
​A: Click the "FULL MIDI EXPORT" button in the bottom right of the ALPHA UI, or click the small download icon ⭳ next to individual tracks to download just that row. You can then drag and drop the resulting .mid file directly into your DAW's timeline. 