**![](/confluence/plugins/servlet/confluence/placeholder/macro?definition=e2luY2x1ZGU6X0hlYWRlciBPU0MgTmFtZXNwYWNlfQ&locale=de_DE&version=2)**<span style="color: rgb(0,128,0);"></span>

# <span style="color: rgb(0,128,0);">**General messages**</span>

**<span style="color: rgb(0,0,0);">Channel messages (Inputs)</span>**

<table class="confluenceTable">

<tbody>

<tr>

<th class="confluenceTh">

<span style="color: rgb(0,0,0);">**OSC Address**</span>

</th>

<th class="confluenceTh">

<span style="color: rgb(0,0,0);">**Direction**</span>

</th>

<th class="confluenceTh">

<span style="color: rgb(0,0,0);">**Type**</span>

</th>

<th class="confluenceTh">

<span style="color: rgb(0,0,0);">**Range**</span>

</th>

<th colspan="1" class="confluenceTh">Since</th>

<th class="confluenceTh">

<span style="color: rgb(0,0,0);">**Comment**</span>

</th>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/input/</span><span style="color: rgb(0,0,0);">n</span><span style="color: rgb(42,80,255);">/level</span>`

</td>

<td class="confluenceTd">

in, out

</td>

<td class="confluenceTd">

float

</td>

<td class="confluenceTd">

[0, 1]

</td>

<td colspan="1" class="confluenceTd">1.7</td>

<td class="confluenceTd">

Sets the level of the channel n to the specified value. 0 is the lowest possible value for this mixer, 1 is the highest possible value.

</td>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/input/</span><span style="color: rgb(0,0,0);">n</span><span style="color: rgb(42,80,255);">/toAux/</span><span style="color: rgb(0,0,0);">m</span> <span style="color: rgb(42,80,255);">/level</span>`

</td>

<td class="confluenceTd">

In, out

</td>

<td class="confluenceTd">

float

</td>

<td class="confluenceTd">

[0, 1]

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

Sets the aux send level of aux m of channel n to the specified value. 0 is the lowest possible value for this mixer, 1 is the highest possible value.

</td>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/input/</span><span style="color: rgb(0,0,0);">n</span><span style="color: rgb(42,80,255);">/channelOn</span>`

</td>

<td class="confluenceTd">

In, out

</td>

<td class="confluenceTd">

Toggle

</td>

<td class="confluenceTd">

0; 1

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

Represents the state of the channel On-Buttons (mute).

</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">

`<span style="color: rgb(42,80,255);">/input/</span><span style="color: rgb(0,0,0);">n</span><span style="color: rgb(42,80,255);">/toAux/<span style="color: rgb(0,0,0);">m</span>/channelOn</span>`

</td>

<td colspan="1" class="confluenceTd">In, out</td>

<td colspan="1" class="confluenceTd">Toggle</td>

<td colspan="1" class="confluenceTd">0; 1</td>

<td colspan="1" class="confluenceTd">2.0</td>

<td colspan="1" class="confluenceTd">Represents the state of the aux-send On-Buttons (mute).</td>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/input/</span><span style="color: rgb(0,0,0);">n</span><span style="color: rgb(42,80,255);">/label</span>`

</td>

<td class="confluenceTd">

In

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

none

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

This is sent by Stereoscope each time a channel page is opened and contains the channels name as set on the mixer.

</td>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/input/</span><span style="color: rgb(0,0,0);">n</span><span style="color: rgb(42,80,255);">/levelLabel</span>`

</td>

<td class="confluenceTd">

In

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

none

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

This message contains the current channel level in dB units.

</td>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/input/</span><span style="color: rgb(0,0,0);">n</span><span style="color: rgb(42,80,255);">/toAux/</span><span style="color: rgb(0,0,0);">m</span> <span style="color: rgb(42,80,255);">/levelLabel</span>`

</td>

<td class="confluenceTd">

in

</td>

<td class="confluenceTd">

string

</td>

<td class="confluenceTd">

none

</td>

<td colspan="1" class="confluenceTd"><span>2.0</span></td>

<td class="confluenceTd">

Contains the current aux send level in dB units.

</td>

</tr>

</tbody>

</table>

<span style="color: rgb(0,0,0);"></span>

<span style="color: rgb(0,0,0);">**Bus messages (Outputs)**</span>

<table class="confluenceTable">

<tbody>

<tr>

<th class="confluenceTh">

<span style="color: rgb(0,0,0);">**OSC Address**</span>

</th>

<th class="confluenceTh">

<span style="color: rgb(0,0,0);">**Direction**</span>

</th>

<th class="confluenceTh">

<span style="color: rgb(0,0,0);">**Type**</span>

</th>

<th class="confluenceTh">

<span style="color: rgb(0,0,0);">**Range**</span>

</th>

<th colspan="1" class="confluenceTh">Since</th>

<th class="confluenceTh">

<span style="color: rgb(0,0,0);">**Comment**</span>

</th>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/output/master/level</span>`

</td>

<td class="confluenceTd">

in, out

</td>

<td class="confluenceTd">

float

</td>

<td class="confluenceTd">

[0, 1]

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

Sets the level of the Master-Fader (Main-Fader/Stereo-Fader) to the specified value.

</td>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/output/aux/</span><span style="color: rgb(0,128,0);">n</span><span style="color: rgb(42,80,255);">/level</span>`

</td>

<td class="confluenceTd">

in, out

</td>

<td class="confluenceTd">

float

</td>

<td class="confluenceTd">

[0, 1]

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

Sets the master fader level of aux n to the specified value.

</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(0,0,255);">`/output/aux/<span style="color: rgb(51,153,102);">n</span>/levelLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd">2.0</td>

<td colspan="1" class="confluenceTd">The Level label in dB of the fader.</td>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/output/bus/</span><span style="color: rgb(0,128,0);">n</span><span style="color: rgb(42,80,255);">/level</span>`

</td>

<td class="confluenceTd">

in, out

</td>

<td class="confluenceTd">

float

</td>

<td class="confluenceTd">

[0, 1]

</td>

<td colspan="1" class="confluenceTd">2.0</td>

<td class="confluenceTd">

Sets the master fader level of bus n to the specified value, if the mixer has busses.

</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(0,0,255);">`/output/bus/<span style="color: rgb(51,153,102);">n</span>/levelLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd">2.0</td>

<td colspan="1" class="confluenceTd">The Level label in dB of the fader.</td>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/output/matrix/</span><span style="color: rgb(0,128,0);">n</span><span style="color: rgb(42,80,255);">/level</span>`

</td>

<td class="confluenceTd">

in, out

</td>

<td class="confluenceTd">

float

</td>

<td class="confluenceTd">

[0, 1]

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

(Planned) Sets the master fader level of matrix n to the specified value, if the mixer has a matrix section.

</td>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/output/omni/</span><span style="color: rgb(0,128,0);">n</span><span style="color: rgb(42,80,255);">/level</span>`

</td>

<td class="confluenceTd">

in, out

</td>

<td class="confluenceTd">

float

</td>

<td class="confluenceTd">

[0, 1]

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

Sets the master fader level of omni output n to the specified value, if the mixer has OMNI outputs.

</td>

</tr>

</tbody>

</table>

<span style="color: rgb(43,105,145);"></span>

<span style="color: rgb(0,0,0);">**Output Delay Messages**</span>

For Yamaha mixers, time information depends on the selected sampling rate of the mixer. If the mixer is synced by wordclock, Stereoscope uses 44,1kHz for internal calculations.

<table class="confluenceTable">

<tbody>

<tr class="confluenceTr">

<th class="confluenceTh">

<span style="color: rgb(0,0,0);">**OSC Address**</span>

</th>

<th class="confluenceTh">

<span style="color: rgb(0,0,0);">**Direction**</span>

</th>

<th class="confluenceTh">

<span style="color: rgb(0,0,0);">**Type**</span>

</th>

<th class="confluenceTh">

<span style="color: rgb(0,0,0);">**Range**</span>

</th>

<th colspan="1" class="confluenceTh">Since</th>

<th class="confluenceTh">

<span style="color: rgb(0,0,0);">**Comment**</span>

</th>

</tr>

<tr class="confluenceTr">

<td class="confluenceTd">

<span style="color: rgb(42,80,255);">/output/bus/</span><span style="color: rgb(0,128,0);">n</span><span style="color: rgb(42,80,255);">/delay</span>

</td>

<td class="confluenceTd">

in, out

</td>

<td class="confluenceTd">

float

</td>

<td class="confluenceTd">

[0, 1]

</td>

<td colspan="1" class="confluenceTd">2.0</td>

<td class="confluenceTd">

Changes the delay time of the nth bus of the mixer, if the mixer supports this feature.

</td>

</tr>

<tr class="confluenceTr">

<td class="confluenceTd">

<span style="color: rgb(42,80,255);">/output/aux/</span><span style="color: rgb(0,128,0);">n</span><span style="color: rgb(42,80,255);">/delay</span>

</td>

<td class="confluenceTd">

in, out

</td>

<td class="confluenceTd">

float

</td>

<td class="confluenceTd">

[0, 1]

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

Changes the delay time of the nth aux master of the mixer, if the mixer supports this feature.

</td>

</tr>

<tr class="confluenceTr">

<td class="confluenceTd">

<span style="color: rgb(42,80,255);">/output/omni/</span><span style="color: rgb(0,128,0);">n</span><span style="color: rgb(42,80,255);">/delay</span>

</td>

<td class="confluenceTd">

In, out

</td>

<td class="confluenceTd">

float

</td>

<td class="confluenceTd">

[0, 1]

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

Changes the delay time of the nth omni output of the mixer, if the mixer supports this feature.

</td>

</tr>

<tr class="confluenceTr">

<td class="confluenceTd">

<span style="color: rgb(42,80,255);">/output/matrix/</span><span style="color: rgb(0,128,0);">n</span><span style="color: rgb(42,80,255);">/delay</span>

</td>

<td class="confluenceTd">

In, out

</td>

<td class="confluenceTd">

float

</td>

<td class="confluenceTd">

[0, 1]

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

(Planned) Changes the delay time of the nth matrix of the mixer, if the mixer supports this feature.

</td>

</tr>

</tbody>

</table>

**Mixer Global Messages**

<table class="confluenceTable">

<tbody>

<tr class="confluenceTr">

<th class="confluenceTh">

<span>OSC Address</span>

</th>

<th class="confluenceTh">

<span>Direction</span>

</th>

<th class="confluenceTh">

<span>Type</span>

</th>

<th class="confluenceTh">

<span>Range</span>

</th>

<th colspan="1" class="confluenceTh">Since</th>

<th class="confluenceTh">

<span>Comment</span>

</th>

</tr>

<tr class="confluenceTr">

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/global/dca/</span><span style="color: rgb(0,128,0);">n</span><span style="color: rgb(42,80,255);">/level</span>`

</td>

<td class="confluenceTd">

in, out

</td>

<td class="confluenceTd">

float

</td>

<td class="confluenceTd">

[0, 1]

</td>

<td colspan="1" class="confluenceTd">3.0</td>

<td class="confluenceTd">

Sets the dca fader level of dca n to the specified value.

</td>

</tr>

</tbody>

</table>