
Function | keys  
---------| ----
Toggle Full Screen |<kbd>Win</kbd>+<kbd>f</kbd> (Vrui 3.1-004 and newer)
Toggle Full Screen |<kbd>F11</kbd> (native OS)


## Saving Interactively Configured Keys & Buttons

In Sarndbox or Vrui application set up key and button functions to your liking. Then open the main menu, go to _Vrui System >> Devices >> Save Input Graph…_. Click on the “OK” button in the file selection box that comes up. 
Change the file name in the selection box by pressing <kbd>F1</kbd> to enter text mode, edit as usual, then press <kbd>F1</kbd> again to go back to tool mode.

This will save the current tool bindings and settings to a file with a `.inputgraph` extension.

The next time you run the application, pass _loadInputGraph <input graph file name>_ on the command line, where <input graph file name> is the name of the file that was created when you saved the graph.

    sarndbox -loadInputGraph my-local-keys.inputgraph ...

For more control and other options edit the `Vrui.cfg` file, see http://lakeviz.org/forums/topic/dry-button-can-it-be-hard-set/#post-1357

### Sources
- http://lakeviz.org/forums/topic/can-we-fixed-the-function-of-each-key/#post-1909
- http://lakeviz.org/forums/topic/dry-button-can-it-be-hard-set/
