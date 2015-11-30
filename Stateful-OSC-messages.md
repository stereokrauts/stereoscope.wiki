<table class="pagecontent" border="0" cellpadding="0" cellspacing="0" width="100%" bgcolor="#ffffff">

<tbody>

<tr>

<td valign="top" class="pagebody">

<div class="pageheader"><span class="pagetitle">Documentation : Stateful Messages</span></div>

<div class="pagesubheading">This page last changed on Aug 19, 2013 by <font color="#0050B2">theide</font>.</div>

# **![](attachments/5832854/5931081.png "logo2_fuer_vollfarbige_hintergruende.png")OSC Namespace Documentation Version 1.7**

<span style="color: rgb(0,128,0);"> </span>

# <span style="color: rgb(0,128,0);">**Stateful messages**</span>

The meaning of the following messages depends on previously sent messages, which makes them _stateful_. Frontend developers keep in mind that the user of the application somehow has to be informed about the current state.

<span style="color: rgb(0,0,0);">**Stateful Messages for Auxiliaries and GEQs  
**</span>

<div class="table-wrap">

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

`<span style="color: rgb(42,80,255);">/stateful/aux/level/fromChannel/</span><span style="color: rgb(0,128,0);">n</span>`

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

Sets the aux send level of the currently selected aux send of channel n to the specified value. 0 is the lowest possible value for this mixer, 1 is the highest possible value.

</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">

`<span style="color: rgb(42,80,255);">/stateful/aux/levelLabel/fromChannel/</span><span style="color: rgb(0,128,0);">n</span>`

</td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd">2.0</td>

<td colspan="1" class="confluenceTd">Sets the aux send level label in dB values.</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">

`<span style="color: rgb(42,80,255);">/stateful/aux/channelOn/fromChannel/</span><span style="color: rgb(0,128,0);">n</span>`

</td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">float</td>

<td colspan="1" class="confluenceTd">0, 1</td>

<td colspan="1" class="confluenceTd">2.0</td>

<td colspan="1" class="confluenceTd">Sets the aux send channel-on (mute) in both directions.</td>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/stateful/aux/level</span>`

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

Sets the aux master level of the currently selected aux send.

</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">

<span style="color: rgb(51,102,255);">`/stateful/aux/levelLabel`</span>

</td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd">2.0</td>

<td colspan="1" class="confluenceTd">Displays a string representing the dB value of the fader.</td>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/stateful/dsp/geq/band/</span><span style="color: rgb(0,128,0);">n</span><span style="color: rgb(42,80,255);">/</span><span style="color: rgb(0,128,0);">left</span><span style="color: rgb(42,80,255);">/level</span>`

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

Sets the level of the left or right band of the nth band of the currently selected GEQ.

</td>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/stateful/dsp/geq/isFlexEq15/hidden</span>`

</td>

<td class="confluenceTd">

in

</td>

<td class="confluenceTd">

Toggle

</td>

<td class="confluenceTd">

0, 1

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

This message is sent by stereoscope with value 0.0 when the currently selected GEQ is of Type FlexEQ15, or 1.0 otherwise. You can use it in TouchOSC when creating an element listening on the address <span style="color: rgb(42,80,255);">/stateful/dsp/geq/isFlexEq15</span>. The element will disappear when it is a FlexEQ15 (and may reveal other controls by doing that...)

</td>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/stateful/dsp/geq/band/</span><span style="color: rgb(0,128,0);">n</span><span style="color: rgb(42,80,255);">/</span><span style="color: rgb(0,128,0);">left</span><span style="color: rgb(42,80,255);">/reset</span>`

</td>

<td class="confluenceTd">

out

</td>

<td class="confluenceTd">

Toggle

</td>

<td class="confluenceTd">

0, 1

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

This will reset the nth band of the left or right side of the currently selected GEQ.

</td>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/stateful/dsp/geq/resetGeq</span>`

</td>

<td class="confluenceTd">

out

</td>

<td class="confluenceTd">

Toggle

</td>

<td class="confluenceTd">

0, 1

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

This will reset the whole currently selected GEQ to zero value on all bands. Needs to be sent twice within a short timeframe to really reset the EQ.

</td>

</tr>

</tbody>

</table>

</div>

<span style="color: rgb(0,128,0);"></span>

<span style="color: rgb(0,0,0);">**Stateful Miscelanious Input Messages**</span>

<span style="color: rgb(0,128,0);"><span style="color: rgb(0,51,102);">The stateful input messages are needed by the channel strip view because their values depends on the currently selected channel. Some of the misc messages address the same values as input channel messages.</span></span>

<span style="color: rgb(0,0,0);"> </span>

<div class="table-wrap">

<table class="confluenceTable">

<tbody>

<tr>

<td class="highlight confluenceTd">OSC Address</td>

<td class="highlight confluenceTd">Direction</td>

<td class="highlight confluenceTd">Type</td>

<td class="highlight confluenceTd">Range</td>

<td class="highlight confluenceTd" colspan="1">Since</td>

<td class="highlight confluenceTd">Comment</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/misc/channelLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td colspan="1" class="confluenceTd">Will be set by Stereoscope automatically, when the channel in the channel strip view changes.</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/misc/channelOn`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">Toggle</td>

<td colspan="1" class="confluenceTd">0, 1</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td colspan="1" class="confluenceTd">Equal to <span style="color: rgb(51,102,255);">`/input/<span style="color: rgb(0,128,0);">n</span>/channelOn`</span> but depends on the currently selected channel strip.</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/misc/channelOnLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td colspan="1" class="confluenceTd">Will be set by Stereoscope automatically, when a channelOn message is received for the currently selected channel.</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/misc/level`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">float</td>

<td colspan="1" class="confluenceTd">0, 1</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td colspan="1" class="confluenceTd">Equal to <span style="color: rgb(51,102,255);">`/input/<span style="color: rgb(0,128,0);">n</span>/level`</span> but depends on the currently selected channel strip.</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/misc/levelLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td colspan="1" class="confluenceTd">Will be set by Stereoscope automatically, when a level value (volume) is received for the currently selected channel.</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/misc/pan`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">float</td>

<td colspan="1" class="confluenceTd">[-1, 1]</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td colspan="1" class="confluenceTd">Sets the panning of the currently selected channel.</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/misc/panLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd">v</td>

<td colspan="1" class="confluenceTd">Will be set by Stereoscope automatically, when a pan message is received.</td>

</tr>

</tbody>

</table>

</div>

<span style="color: rgb(0,0,0);"></span>

<span style="color: rgb(0,0,0);">**Stateful Input Parametric Equalizer Messages  
**</span>

<div class="table-wrap">

<table class="confluenceTable">

<tbody>

<tr>

<td class="highlight confluenceTd">OSC Address</td>

<td class="highlight confluenceTd">Direction</td>

<td class="highlight confluenceTd">Type</td>

<td class="highlight confluenceTd">Range</td>

<td class="highlight confluenceTd" colspan="1">Since</td>

<td class="highlight confluenceTd">Comment</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd">

<span style="color: rgb(51,102,255);">`/s``tateful/input/peq/peqOn`</span>

</td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">Toggle</td>

<td colspan="1" class="confluenceTd">0, 1</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/peq/peqOnLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(255,0,0);">`/stateful/input/peq/hpfOn`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">Toggle</td>

<td colspan="1" class="confluenceTd">0, 1</td>

<td colspan="1" class="confluenceTd">Planned.</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(255,0,0);">`/stateful/input/peq/hpfOnLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd">Planned.</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(255,0,0);">`/stateful/input/peq/lpfOn`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">Toggle</td>

<td colspan="1" class="confluenceTd">0, 1</td>

<td colspan="1" class="confluenceTd">Planned.</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(255,0,0);">`/stateful/input/peq/lpfOnLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd">Planned.</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/peq/mode`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">Toggle</td>

<td colspan="1" class="confluenceTd">0, 1</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/peq/modeLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/peq/band/<span style="color: rgb(0,128,0);">n</span>/q`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">float</td>

<td colspan="1" class="confluenceTd">[0, 1]</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td colspan="1" class="confluenceTd">There are issues with Yamaha mixers, as Yamaha encodes the filter type (Shelving/HPF/LPF) in this parameter.</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/peq/band/<span style="color: rgb(0,128,0);">n</span>/qLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/peq/band/<span style="color: rgb(0,128,0);">n</span>/f`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">float</td>

<td colspan="1" class="confluenceTd">[0, 1]</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/peq/band/<span style="color: rgb(0,128,0);">n</span>/fLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/peq/band/<span style="color: rgb(0,128,0);">n</span>/g`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">float</td>

<td colspan="1" class="confluenceTd">[0, 1]</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/peq/band/<span style="color: rgb(0,128,0);">n</span>/gLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

</tbody>

</table>

</div>

**Stateful Input Dynamics Messages**

<div class="table-wrap">

<table class="confluenceTable">

<tbody>

<tr>

<td class="highlight confluenceTd">OSC Address</td>

<td class="highlight confluenceTd">Direction</td>

<td class="highlight confluenceTd">Type</td>

<td class="highlight confluenceTd">Range</td>

<td class="highlight confluenceTd" colspan="1">Since</td>

<td class="highlight confluenceTd">Comment</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/dynaOn`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">Toggle</td>

<td colspan="1" class="confluenceTd">0, 1</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/dynaOnLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(255,0,0);">`/stateful/input/dynamics/n/dynaType`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">float</td>

<td colspan="1" class="confluenceTd">[0, 1]</td>

<td colspan="1" class="confluenceTd">Planned.</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(255,0,0);">`/stateful/input/dynamics/n/dynaTypeLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd">Planned.</td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/attack`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">float</td>

<td colspan="1" class="confluenceTd">[0, 1]</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/attackLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/decay`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">float</td>

<td colspan="1" class="confluenceTd">[0, 1]</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/decayLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/gain`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">float</td>

<td colspan="1" class="confluenceTd">[0, 1]</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/gainLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/hold`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">float</td>

<td colspan="1" class="confluenceTd">[0, 1]</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/holdLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/knee`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">float</td>

<td colspan="1" class="confluenceTd">[0, 1]</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/kneeLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/range`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">float</td>

<td colspan="1" class="confluenceTd">[0, 1]</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/rangeLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/ratio`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">float</td>

<td colspan="1" class="confluenceTd">[0, 1]</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/ratioLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/release`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">float</td>

<td colspan="1" class="confluenceTd">[0, 1]</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/releaseLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/threshold`</span></td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">float</td>

<td colspan="1" class="confluenceTd">[0, 1]</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

<tr>

<td colspan="1" class="confluenceTd"><span style="color: rgb(51,102,255);">`/stateful/input/dynamics/<span style="color: rgb(0,128,0);">n</span>/thresholdLabel`</span></td>

<td colspan="1" class="confluenceTd">in</td>

<td colspan="1" class="confluenceTd">string</td>

<td colspan="1" class="confluenceTd">none</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

</tr>

</tbody>

</table>

</div>

<span style="color: rgb(0,0,0);">**Graphical Equalizer Messages**</span>

These messages are planned for a future release. Only stateful GEQ is currently implemented.

<div class="table-wrap">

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

`<span style="color: rgb(42,80,255);">/dsp/geq/band/</span>n<span style="color: rgb(42,80,255);">/</span> left<span style="color: rgb(42,80,255);">/</span>m<span style="color: rgb(42,80,255);">/level</span>`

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

<td class="confluenceTd">

Planned.

</td>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/dsp/geq/</span>n<span style="color: rgb(42,80,255);">/isFlexEq15/hidden</span>`

</td>

<td class="confluenceTd">

in

</td>

<td class="confluenceTd">

Toggle

</td>

<td class="confluenceTd">

0, 1

</td>

<td class="confluenceTd">

Planned.

</td>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/dsp/geq/</span>n<span style="color: rgb(42,80,255);">/band/</span>left<span style="color: rgb(42,80,255);">/</span>m<span style="color: rgb(42,80,255);">/reset</span>`

</td>

<td class="confluenceTd">

out

</td>

<td class="confluenceTd">

Toggle

</td>

<td class="confluenceTd">

0, 1

</td>

<td class="confluenceTd">

Planned.

</td>

</tr>

<tr>

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/dsp/geq/</span>n<span style="color: rgb(42,80,255);">/resetGeq</span>`

</td>

<td class="confluenceTd">

out

</td>

<td class="confluenceTd">

Toggle

</td>

<td class="confluenceTd">

0, 1

</td>

<td class="confluenceTd">

Planned.

</td>

</tr>

</tbody>

</table>

</div>

<div class="tabletitle"><a name="attachments">

## Attachments:

</a></div>

<div class="greybox" align="left">![](images/icons/bullet_blue.gif) [logo2_fuer_vollfarbige_hintergruende.png](attachments/5832923/5931056.png) (image/png)  
![](images/icons/bullet_blue.gif) [osc-directions](attachments/5832923/5931057) (text/xml)  
![](images/icons/bullet_blue.gif) [osc-directions.png](attachments/5832923/5931058.png) (image/png)  
![](images/icons/bullet_blue.gif) [logo2_icon-01.png](attachments/5832923/5931059.png) (image/png)  
![](images/icons/bullet_blue.gif) [worddav89ec4f0ee87ae6bf13d0c215b7298fe6.png](attachments/5832923/5931060.png) (image/png)  
![](images/icons/bullet_blue.gif) [worddav5ffa6553534e924b4834bb9fa419cc30.png](attachments/5832923/5931061.png) (image/png)  
![](images/icons/bullet_blue.gif) [worddav0f1162cdc00ec07f9c917ba1d9b76ca6.png](attachments/5832923/5931062.png) (image/png)  
</div>

</td>

</tr>

</tbody>

</table>

<table border="0" cellpadding="0" cellspacing="0" width="100%">

<tbody>

<tr>

<td height="12" background="https://development.stereokrauts.com/confluence/images/border/border_bottom.gif">![](images/border/spacer.gif)</td>

</tr>

<tr>

<td align="center"><font color="grey">Document generated by Confluence on Nov 30, 2015 22:22</font></td>

</tr>

</tbody>

</table>