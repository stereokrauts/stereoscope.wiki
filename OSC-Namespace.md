* [General Messages](General OSC Messages)
* [Stateful Messages](Stateful OSC Messages)
* [System Messages](System OSC Messages)

# <span style="color: rgb(0,0,0);">Conventions used in this document</span><span style="color: rgb(0,0,0);"></span>**<span style="color: rgb(0,0,0);">  
</span>**



<table class="wysiwyg-macro" data-macro-name="note" style="background-image: url(/confluence/plugins/servlet/confluence/placeholder/macro-heading?definition=e25vdGV9&amp;locale=de_DE&amp;version=2); background-repeat: no-repeat;" data-macro-body-type="RICH_TEXT">

<tbody>

<tr>

<td class="wysiwyg-macro-body">Please read this section carefully as it contains essential informations!</td>

</tr>

</tbody>

</table>

Stereoscope uses the string "stereoscope" below the global root namespace of OSC (<span style="color: rgb(42,80,255);">/</span>) to identify all of it's messages. If an address is defined in this document as <span style="color: rgb(42,80,255);">/input/1/level</span>, it means that the message that is presented on the OSC bus is addressed as <span style="color: rgb(42,80,255);">**/stereoscope**/input/1/level</span>).

## <span style="color: rgb(0,0,0);">**The direction column**</span>

Message directions are provided from the **view of the frontend**, not the mixer:

## ![](/confluence/download/attachments/5177443/osc-directions.png?version=4&modificationDate=1336065559000)  

<span style="color: rgb(0,0,0);">**Typography**</span>

<span style="color: rgb(0,0,255);">`Blue monospaced text`</span> denotes an OSC address  
<span style="color: rgb(255,0,0);">`Red monospaced text`</span> denotes an OSC address that is planned and will not work in the current stable version of Stereoscope.  
`Black monospaced text` denotes an optional part of an OSC address, that can be left out. There should be details provided in the comment section.  
<span style="color: rgb(0,128,0);">`Green monospaced text`</span> denotes a variable part of an OSC address, which will most likely be a channel number. There should be details provided in the comment section.

## Examples

The following samples should give you a feeling of how it works:

*   If you want to address input channel 23 of your mixer you would use the message  
    `<span style="color: rgb(42,80,255);">/stereoscope/input/23/level</span>`  
    with a value range of 0.0 – 1.0 of the datatype float.

*   A label associated with this channel has the message`<span style="color: rgb(42,80,255);">  
    /stereoscope/input/23/label</span>`  
    with a string value that will be replaced by Stereoscope with the four digit channel name defined by the mixer.

*   And if you want to create a toggle button that changes the focus of Stereoscope to aux5 you would use`<span style="color: rgb(42,80,255);">  
    /stereoscope/system/state/selectedAux/changeTo/5</span>`  
    with a value in the range of 0.0 -– 1.0 (which doesn't matter inis ignored in this special this case).

You can investigate the TouchOSC layout files on our website for more information.<span style="color: rgb(255,255,255);">R</span>