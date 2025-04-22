I was able to incorporate a drag and drop functionality to the Editor tab. I override the dragEnterEvent() and dropEvent() methods in the editor.py widget.

The normal input behavior through the on_input_data() method is to call the ImportSingleProfileDialog dialog object, which has a method called do_import(). In my case, I can't use this, so I created a do_import() method in the editor widget.

* I also need to get the drag and drop feature in the dataplot.py widget. Re-use of the do_import() method will probably be necessary.
* I probably will have to think of what to do when multiple files get dropped.
* I need to build this functionality for all supported data files.
