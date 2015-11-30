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

`<span style="color: rgb(42,80,255);">/system/resync</span>`

</td>

<td class="confluenceTd">

out

</td>

<td class="confluenceTd">

none

</td>

<td class="confluenceTd">

none

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

This message will signal Stereoscope to resend the whole mixer state.

</td>

</tr>

<tr class="confluenceTr">

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/system/heartbeat/n</span>`

</td>

<td class="confluenceTd">

in

</td>

<td class="confluenceTd">

Toggle

</td>

<td class="confluenceTd">

0; 1

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

Can be used as a heartbeat signal on the frontend. N is either 1 or 2, the status will alternate between those two OSC addresses.

</td>

</tr>

</tbody>

</table>

</div>

<span style="color: rgb(0,0,0);">**Messages Changing the Internal State of Stereoscope**</span>

<div class="table-wrap">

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

`<span style="color: rgb(42,80,255);">/system/state/selectedAux/label</span>`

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

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

This label is sent each time a different aux send is selected from the frontend, and contains a text identifying the current aux send.

</td>

</tr>

<tr class="confluenceTr">

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/system/state/selectedAux/changeTo/</span><span style="color: rgb(0,128,0);">n</span>`

</td>

<td class="confluenceTd">

in, out

</td>

<td class="confluenceTd">

float

</td>

<td class="confluenceTd">

ignored

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

When sent, this message will set the currently selected aux send to n for this frontend. The float content of the message will be ignored. When a new aux is selected, all other aux send change buttons will receive a reset message, setting their value to 0.0.

</td>

</tr>

<tr class="confluenceTr">

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/system/state/selectedGeq/label</span>`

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

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

This label is sent each time a different GEQ is selected from the frontend, and contains a text identifying the current GEQ.

</td>

</tr>

<tr class="confluenceTr">

<td class="confluenceTd">

`<span style="color: rgb(42,80,255);">/system/state/selectedGeq/changeTo/</span><span style="color: rgb(0,128,0);">n</span>`

</td>

<td class="confluenceTd">

in, out

</td>

<td class="confluenceTd">

float

</td>

<td class="confluenceTd">

ignored

</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td class="confluenceTd">

When sent, this message will set the currently selected graphical equalizer to n for this frontend. The float content of the message will be ignored. When a new GEQ is selected, all other aux send change buttons will receive a reset message, setting their value to 0.0.

</td>

</tr>

<tr class="confluenceTr">

<td colspan="1" class="confluenceTd">

<pre>/system/state/selectedInput/changeTo/n</pre>

</td>

<td colspan="1" class="confluenceTd">in, out</td>

<td colspan="1" class="confluenceTd">float</td>

<td colspan="1" class="confluenceTd">ignored</td>

<td colspan="1" class="confluenceTd"><span>1.7</span></td>

<td colspan="1" class="confluenceTd">When sent, this message will set the currently selected input channel to n for this frontend. The float content of the message will be ignored. When a new input channel is selected, all other input channel change buttons will receive a reset message, setting their value to 0.0.</td>

</tr>

</tbody>

</table>
