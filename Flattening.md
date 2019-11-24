<p>We make some relaxation cuts on the inflated cortical surface before performing the flattening in order to avoid unnecessary distortion in the flat map.</p>


&nbsp;
<h4>Relaxation Cut</h4>

<p>Firstly, load the surface you want to flat in the tksurfer:</p>
<code>
tksurfer SUBJECT HEMISPHERE SURFACE
</code>
<p>In order to make the relaxation cut more precisely, you can overlay either a curvature file through the <kbd>File->Curvature->Load Curvature</kbd> menu
or an annotation file through the <kbd>File->Label->Load Label</kbd> menu on it to visualize different regions of the cortical surface while cutting.</p>

<p>To make a line cut, left click to select all the points in the line and then click on the <kbd>Cut Line</kbd> icon. To cut a closed line, left click to select all the points in the line and click on the <kbd>Cut Closed Line</kbd>icon. Then left Click a random area outside the closed line adn then click on <kbd>Fill Uncut Area</kbd>.</p>

<p>To save the cuts, select the <kbd>File->Patch->Save Patch As</kbd> with the name: <stmp>?h.patch.3d</stmp>.</p>

<p><b><i>Note that</i></b> :
<ul>
<li>the cuts extend to the outer edge of the medial wall where the lateral surface would begin. There are no cuts on the lateral surface. </li>
<li>right click before making a cut, which will clear previous points.</li> 
<li>try to make cuts fairly close together; if they are too far appart, the cut fails.</li> 
<li>do not click on an already existing star or an already created line because this will make the cut fail. </li>
</ul>
</p>


&nbsp;
<h4>Flat the surface</h4>
<p>Navigate to the folder with the surface you want to flat. Then run <a href="http://freesurfer.net/fswiki/mris_flatten">mris_flatten</a>: </p>
<code>
mris_flatten [options] &#60;input patch> &#60;output patch>
</code>
<p>Usually the output patch is named with: <stmp>?h.patch.flat</stmp>.</p>


&nbsp;
<h4>Visualization</h4>
<p>To check the result, you can firstly load your surface in the tksurfer, which is metioned above. Then load the flat map through the <kbd>File->Patch->Load Patch</kbd>. You can also overlay the curvature file and the annotation file on it for better visualization.</p>
