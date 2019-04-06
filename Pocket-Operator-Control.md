## Pocket Operator Control

  Midi channel can be changed by `po_midi_channel` in `po_setting.h` or in the sd config file (`config.cfg`)
  
  **All 23 buttons on the PO are triggered by Midi notes. I didn't want to use MIDI CC because it doesn't tell us when the pads is   released.**
  

  There are two modes of operation, mode one is for controller with more than 16 pads/keys and mode 2 for controller with 16 pads/keys and  at least 3 knob.  The modes can be switched by `po_cc_control`.

  1. When `po_cc_control` is 0, the adapter is in mode 1, this means all 23 buttons on the PO are assigned to separate midi notes. See below for more specification on midi assignment. **This is probably the mode you want to use and it is the mode used in the video**
  2. In Mode 2 (when `po_cc_control` is 1), midi_cc_knob_9 which can switch the behavior of the midi keys/pads.
  
    1. midi_cc_knob_9 is 0  -> The 16 midi pads/keys are assigned to the 1-16 buttons on the PO
    2. midi_cc_knob_9 is 1 -> The 16 midi pads/keys are assigned to the play,write,sound,bpm,pattern,fx,special
    3. midi_cc_knob_9 is 2 -> The FX button is pressed, The 16 midi pads/keys are assigned to 1-16 buttons
    4. midi_cc_knob_9 is 3 -> The special(top right) buttons is pressed. the 16 midi pads/keys are assigned to 1-16 buttons
    5. midi_cc_knob_9 is 4 -> The write buttons is pressed. 16 midi pads/keys are assigned to 1-16 buttons. Switching to another mode from        this mode will pressed the write button again, turning the light off.
    
    In mode 2, sound pattern and volume are also controlled by MIDI CC
    1. midi_cc_knob_10 -> Sounds 1-16
    2. midi_cc_knob_11 -> Pattern 1-16
    3. midi_cc_knob_12 -> Volume 1-16

The schema of the midi notes is as follows:
1. midi_note_1 -> PO_BUTTON_9
2. midi_note_2 -> PO_BUTTON_10
3. midi_note_3 -> PO_BUTTON_11
4. midi_note_4 -> PO_BUTTON_12
5. midi_note_5 -> PO_BUTTON_13
6. midi_note_6 -> PO_BUTTON_14
7. midi_note_7 -> PO_BUTTON_15
8. midi_note_8 -> PO_BUTTON_16
9. midi_note_9 -> PO_BUTTON_1
10. midi_note_10 -> PO_BUTTON_2
11. midi_note_11 -> PO_BUTTON_3
12. midi_note_12 -> PO_BUTTON_4
13. midi_note_13 -> PO_BUTTON_5
14. midi_note_14 -> PO_BUTTON_6
15. midi_note_15 -> PO_BUTTON_7
16. midi_note_16 -> PO_BUTTON_8
17. midi_note_17 -> PO_BUTTON_SOUND
18. midi_note_18 -> PO_BUTTON_PATTERN
19. midi_note_19 -> PO_BUTT1. M
20. midi_note_20 -> PO_BUTTON_SPECIAL
21. midi_note_21 -> PO_BUTTON_FX
22. midi_note_22 -> PO_BUTTON_PLAY
23. midi_note_23 -> PO_BUTTON_WRITE

## Changing MIDI assignemnt

The easiest way to change MIDI note and MIDI cc assignment is to use the sd config file `config.cfg`. You need to put the file in the root directory of the SD card.

The first 23 lines are for midi notes assignment. Value of the right hand side of = sign should be between 1-127 as per MIDI convention