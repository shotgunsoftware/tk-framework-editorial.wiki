The Editorial Framework implements utilities to read EDL files and manipulate timecodes.


# Dealing with timecodes
* A Timecode class provided
```
    tc = Timecode("01:00:00:00", fps=24 )
    tc2 = Timecode("01:00:00:05", fps=24 )
    tc3 = tc2 - tc
    print tc3.to_frame()
```
# Reading an EDL with an EditList instance
* Typical use of EditList could look like that :
```  
    # Define a visitor to extract some extra information from comments or locators
    def edit_parser(edit):
        # New attributes can be added on the fly
        if edit.id % 2:
            edit.is_even = False
        else:
            edit.is_even = True

    edl = EditList(file_path="/tmp/my_edl.edl", visitor=edit_parser)
    for edit in edl.entries:
        print str(edit)
        # Added attributes are reachable like regular ones
        print edit.is_even
```

