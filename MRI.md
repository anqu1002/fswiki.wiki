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
recon-all -i in.vol -s subjid -all
</code>
<p>where:</p>
<ul>
 <li>flag -i means the input volume</li>
<li> flag -s will create a folder called subjid in <samp>SUBJECTS_DIR</samp> that stores all the outputs.</li>
<li> flag -all means that all the processing steps will be done.</li>
</ul>
<p>If you have a permission error when using this function, try:</p>
<code>
sudo chmod -R a+w $SUNJECTS_DIR
</code>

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
<p>If your MRI volume is of good quality, such as strong contrast between the tissue types,  no movement and high resolution, then <samp>recon-all</samp>will likely run without errors. If not, it will cause failures.</p>

<p>There are two types of failure modes, hard failure and soft failure. Hard failure is the situation that <samp>recon-all</samp> are not able to finish the whole processing procedure and exit permaturely. Soft failure means that <samp>recon-all</samp> are able to finish the reconstruction procedure while the results are not satisfying and need manually modification.</p>

<h4>Hard Failure</h4>
<h4>Soft Failure</h4>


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


