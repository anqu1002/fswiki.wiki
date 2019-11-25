<p>FreeSurfer offers banches of functions to create computerized models of MRI brain image.</p>
<p>In order to be able to generate outputs with good quality, FreeSurfer has some requirements for the input data:</p>
<ul><p>The processing procedures for the creation of cortical models require good quality T1 weighted MRI data, such as a Siemens MPRAGE or GE SPGR sequence with approximately 1mm<sup>3</sup> resolution (although a variety of quality data sets can be processed with additional manual intervention). Thickness should not exceed 1.5mm. The best FreeSurfer processing results come from scans having excellent gray/white matter contrast.</p></ul>






&nbsp;
<h3>Recon-all</h3>
<p>FreeSurfer provides a powerful function called recon-all to automatically process the raw MRI volume data and also reconstruct the cortical surfaces from that.  </p>
<p>The processing stages in recon-all are listed below:</p>
<ul>
<li>Motion Correction and Conform</li>
<li>Non-Uniform intensity normalization</li>
<li>Talairach transform computation</li>
<li>Intensity Normalization 1</li>
<li>Skull Strip</li>
<li>EM Register (linear volumetric registration)</li>
<li>CA Intensity Normalization</li>
<li>CA Non-linear Volumetric Registration</li>
<li>Remove Neck</li>
<li>LTA with Skull</li>
<li>CA Label (Volumetric Labeling) and Statistics</li>
<li>Intensity Normalization 2</li>
<li>White matter segmentation</li>
<li>Edit WM With ASeg</li>
<li>Fill </li>
<li>Tessellation (begins per-hemisphere operations)</li>
<li>Smooth1</li>
<li>Inflate1</li>
<li>QSphere</li>
<li>Automatic Topology Fixer</li>
<li>Final Surfs (start here for brain edits for pial surf)</li>
<li>Smooth2</li>
<li>Inflate2</li>
<li>Spherical Mapping</li>
<li>Spherical Registration</li>
<li>Spherical Registration, Contralateral hemisphere</li>
<li>Map average curvature to subject</li>
<li>Cortical Parcellation - Desikan_Killiany and Christophe (Labeling)</li>
<li>Cortical Parcellation Statistics</li>
<li>Cortical Ribbon Mask</li>
<li>Cortical Parcellation mapping to Aseg</li>
</ul>

<p>Prior to perform all the prcessing process, convert your input data into freesurfer legal input format, such as <samp> .nii, .nii.gz and .mgz</samp> by using <a href="https://surfer.nmr.mgh.harvard.edu/fswiki/mri_convert">mri_convert</a>. </p>
<p><font color="red"><b>Notes for specifying orientation:</b></font></p>
<p>Do not use <samp>mri_convert</samp> to try to change the orientation for your data. This is only to be used when the orientation information in the input file is <b><i>wrong</i></b>. If it is correct, this will make it wrong! </p>
<p>Then run the <a href="https://surfer.nmr.mgh.harvard.edu/fswiki/recon-all">recon-all</a> command as below:</p>
<code>
recon-all -i in.vol -subj subjid -all
</code>
<p>where:</p>
<ul>
 <li>flag -i means the input volume</li>
<li> flag -subj will create a folder called subjid in <samp>SUBJECTS_DIR</samp> that stores all the outputs.</li>
<li> flag -all means that all the processing steps will be done.</li>
</ul>

<p>Usually, recon-all will take 6-24 hours to process a MRI volume data.</p>

<p>All the outputs are saved in 8 folders under the <samp>$SUBJECTS_DIR/subjid/</samp>:</p>
<ul>
<li>mri: output volumes and transformations</li>
<li>surf: output surfaces</li>
<li>labels: labels and annotation files for surface parcellation</li>
<li>stats: statistic files</li>
<li>scripts: log files and records of all the processing command.</li>
<li>tmp: modification files</li>
<li>touch/trash: I never used</li>
</ul>

I also listed some output files that I used often in my work:
<ul>
<li>Motion corrected average output: mri/rawavg.mgz</li>
<li>Transformations: mri/transforms/&#42;.xfm, mri/transformations/&#42;.lta</li>
<li>Intensity normalization output: mri/T1.mgz</li>
<li>Skull striped output:mri/brainmask.mgz</li>
<li>Subcortical segmentation:mri/aseg.mgz</li>
<li>White matter volume:mri/wm.mgz</li>
<li>White/pial surfaces: surf/?h.white, surf/?h.pial</li>
<li>Inflated surfaces: surf/?h.inflated</li>
<li>Annotation file for visualizing parcellation: label/?h.aparc.a2009s.annot, label/?h.aparc.annot</li>
</ul>
&nbsp;














<h3>Troubleshooting</h3>
<p>If your MRI volume is of good quality, such as strong contrast between the tissue types,  no movement and high resolution, then <samp>recon-all</samp> will likely run without errors. If not, it will cause failures.</p>

<p>There are two types of failure modes, hard failure and soft failure. Hard failure is the situation that <samp>recon-all</samp> are not able to finish the whole processing procedure and exit permaturely. Soft failure means that <samp>recon-all</samp> are able to finish the reconstruction procedure while the results are not satisfying and need manually modification.</p>





<h4>Hard Failures</h4>
<p>Hard failures will occur when:</p>
<ul>
<li> No write permission to the current disk.</li>
<li> The disk space is not sufficient.</li>
<li> Problems with the anatomical image such as too much motion.</li>
</ul>

<p>If you have a permission error when using <samp>recon-all</samp>function, try:</p>
<code>
sudo chmod -R a+w $SUNJECTS_DIR
</code>
<p>If your disk space is insufiicient, try to change a computer with the sufficient space. Please also recheck the system requirements of freesurfer in the page <a href="https://github.com/anqu1002/fswiki/wiki/Download-and-Install">Download and Install</a> and input data quality requirements in the above. </p>

<p>If your hard failure is none of the above senarios, try to return to the step that failed and verify the ourput from the last successful step. Search FreeSurfer mailing list for this problem. Run modified version of command if needed. If you still cannot solve the problem after doing everything above, email the mailing list.</p>

<p><i>Please note that</i> some soft failures such as surface topological defect will also result in the <samp>recon-all</samp> exit its processing stream. </p>




<h4>Soft Failure</h4>
If your <samp>recon-all</samp> command finished without any error, you still need to double check:
<ul>
<li>skull stripped output: <samp>brainmask.mgz</samp> in case any skull stripping error.</li>
<li>white matter and white surface outputs: <samp>wm.mgz</samp> and <samp>?h.white</samp> in case any white matter segmentation error and white surface error.</li>
<li>pial surface output:<samp>?h.pial</samp> in case any pial surface error.</li>
<li>surface outputs: <samp>?h.white</samp> and <samp>?h.pial</samp> in case any topological defects.</li>
</ul>



&nbsp;
<p><b><i>Skull stripping error</i></b>: </p>
<ul>
<p>If too much parts removed from your skull stripped output , such as something missing from the cortex or the cerebellum, you can either clone in the missing pieces manually or adjust the parameters from the <samp>mri_watershed</samp> as bellow to do it automatcally. </p>
<code>
recon-all -skullstrip -wsthresh &#60;h> -clean-bm -no-wsgcaatlas -subjid &#60;subjid> 
</code>
<p>Where the parameter <samp>&#60;h></samp> after the flag <samp>-wsthresh</samp> denotes the preflooding height. Range of it is between 1 and 50 and the default value is 25. Increase of the preflooding height means to strip less. The flag <samp>-clean-bm</samp> is used to instruct <samp>recon-all</samp> to write over the old <samp>brainmask.mgz</samp> with your new edits. Without this flag, your changes will not take affect. If you suspect that certain anatomy could be an outlier, and may be responsible for making the skullstripping step fail or produce poor results, then you can try to use the <samp>-no-wsgcaatlas</samp> flag, where wsgcaatlas denotes with skull gaussian classifier array atlas. The flag <samp>-subjid</samp> is replaced with your subject.</p>
<p>You can also manually clone the missing pieces by clicking the <samp>Voxel Edit</samp> in the freeview. You can find the botton under <kbd>Action->Voxel Edit</kbd>. Find the <kbd>Clone Voxel</kbd> in the button bar at the top of the appearing pop-up window.</p>
<p>If too much dura left, it is quicker to try and rerun the skull strip step using <samp>-gcut</samp> flag than to do manual editing. </p>
<code>
recon-all -skullstrip -clean-bm -gcut -subjid &#60;subjid> 
</code>
<p>After improving your bad skull strip image, run the following command to regenerate the Freesurfer outputs with your new skull stripped image:</p>
<code>
recon-all -s &#60;subject> -autorecon2 -autorecon3 
</code>
</ul>



<p><b><i>White Matter and White Surface Error</i></b></p>
<ul>
<p>In my study, I only have the white surface error, where some white matters are being excluded from the white surface. This problem results from the non-parametric non-uniform intensity normalization. After the intensity normalization, most white matters should be close to 110. However the white matter whose intensity is far less than 110 would be excluded from the surface tessellation.</p>
<p>In order to solve this problem, we add control points in the <samp>brainmask.mgz</samp>, which is used to rescale the intensity near the control points. Please note that the control points must be replaced in the voxels that should exactly be white matter but the intensity is not 110.</p>
<p>To add a control points, open the volumes you use for reference in freeview and click on <kbd>File->New Point Set</kbd> botton in the menu. Enter <samp>control.dat</samp> as the name of the new point set, verify the <kbd>control points</kbd> option is selected and the template volume is <samp>brainmask</samp> and click OK. Left-mouse button clicking will create a control point and holding down the <kbd>Shift</kbd> button and left-click will delete a control point. The selected voxel will appear as small green dots.</p>
<p>After selecting all the control points, go to <kbd>File->Save Point Set</kbd>. Enter <samp>control.dat</samp> as the filename and change the file path to <samp>subjid/tmp/control.dat</samp>. Double check the <kbd>contrl points</kbd> option is selected  before saving. Once everything is done, rerun recon-all to as follows:</p>
<code>
recon-all -autorecon2-cp -autorecon3 -subjid subjid
</code>
</ul>





<p><b><i>Pial Surface Error</i></b></p>
<ul>
<p>The pial surface is created by expanding the white matter surface. So please make sure that your white surface is correct prior doing this. In most cases, the pial surface error is that some voxels that not belong to the pial surface includes into pial surface during the surface generation. So if your pial surface includes too much dura in the <samp>brainmask.mgz</samp>, what you can do is to manually erase the voxels of the dura in the <samp>brainmask.mgz</samp> volume and then regenerate the surface by using the following command:</p>
<code>
recon-all -autorecon-pial -subjid subjid
</code>
</ul>




<p><b><i>Topological Defect</i></b></p>
<ul>
<p>Topological defect denotes the situation that there are holes or handles appearing in the surface. These topology errors are actually due to white matter segmentation errors. For example, the white matter is labeled as non-white matter or non-white matter is labeled as white matter. Edit the white matter volume <samp>wm.mgz</samp> will fix this problem.</p>
</ul>











&nbsp;
&nbsp;
<h3>Step Wise Directives</h3>
<h4>Motion correction</h4>
<p>Correct for small motions between multiple source volumes and then average them together by using <a href="https://surfer.nmr.mgh.harvard.edu/fswiki/mri_robust_template">mri_robust_template:</a></p>
<code>
mri_robust_template --mov &#60;tp1.mgz> &#60;tp2.mgz> ... --template &#60;template.mgz> --satit [options]
</code>




<h4>Non-Uniform intensity normalization</h4>
<p>Non-parametric Non-uniform intensity Normalization,
corrects for intensity non-uniformity in MR data by using <a href="https://surfer.nmr.mgh.harvard.edu/fswiki/mri_nu_correct.mni">mri_nu_correct.mni</a>:</p>
<code>
mri_nu_correct.mni --i &#60;in.volume> --o &#60;out.volume>
</code>






<h4>Talairach</h4>
<p>This computes the affine transform from the input volume to the MNI305 atlas by using <a href="http://freesurfer.net/fswiki/talairach_avi">talairach_avi</a>:</p>
<code>
talairach_avi --i &#60;in.volume> --xfm &#60;trans.xfm>
</code>



<h4>Intensity Normalization</h4>
<p>Perform the intensity normalization of the input volume by using <a href="https://surfer.nmr.mgh.harvard.edu/fswiki/mri_normalize">mri_normalize</a>:</p>
<code>
mri_normalize &#60;in.volume> &#60;out.volume>
</code>




<h4>Skull Strip</h4>
<p>Remove the skull and other non-brain tissue by using <a href="http://freesurfer.net/fswiki/mri_watershed">mri_watershed</a>:</p>
<code>
mri_watershed [options] &#60;in.volume> &#60;out.volume>
</code>




<h4>White Matter Segmentation</h4>
<p>Segment white matter from the input volume based on voxel value to produce the wm volume by using <a href="http://freesurfer.net/fswiki/mri_segment">mri_segment</a>:</p>
<code>
mri_segment &#60;classifierfile> &#60;in.vol> &#60;out.vol> [options]
</code>




<h4>Tessellation(per-hemisphere operations)</h4>
<ul>
<li>Let the neighbors of all voxels labeled as WM have a face in common - no edges or corners allowed by using <a href="http://surfer.nmr.mgh.harvard.edu/fswiki/mri_pretess">mri_pretess</a>:</li>
<code>
mri_pretess [options] filled.vol labelstring norm.vol newfilled.vol
</code>

<li>Create a surface by tessellating given in.vol <a href="http://freesurfer.net/fswiki/mri_tessellate">mri_tessellate</a>:</li>
<code>
mri_tessellate [options] &#60;invol> &#60;labelvalue> &#60;outsurf>
</code>

<li>Remove small surface components, not connected to the main body by using mris_extract_main_component:</li>
<code>
mris_extract_main_component &#60;in.surf> &#60;out.surf>
</code>

</ul>






<h4>Surface Smooth</h4>
<p>Smooths the tessellation of a cortical surface by using <a href="http://freesurfer.net/fswiki/mris_smooth">mris_smooth</a>:</p>
<code>
mris_smooth [options] &#60;in.surf> &#60;out.surf>
</code>

<h4>Surface Inflation</h4>
<p>Inflate the cortical surface by using <a href="http://freesurfer.net/fswiki/mris_inflate">mris_inflate</a>:</p>
<code>
mris_inflate [options] &#60;in.surf> &#60;out.surf>
</code>





<h4>Sphere</h4>
<p>Spherical transformation of the surface by using <a href="http://freesurfer.net/fswiki/mris_sphere">mris_sphere</a></p>
<code>
mris_sphere [options] &#60;in.surf> &#60;out.surf>
</code>


