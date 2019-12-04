
<h4>Mapping fMRI data onto surface </h4>

<p>In FreeSurfer, they provide some functions to sample the intensities of the 4D fMRI series onto the surface. Before doing this, you need to generate a surface from its corresponding MRI following the steps in the page <a href="https://github.com/anqu1002/fswiki/wiki/MRI">MRI</a></p>
<p>First of all, register your fMRI series with its anatomical data which is used to generate the surface you want to sample to. This can be done by using <a href="https://surfer.nmr.mgh.harvard.edu/fswiki/bbregister">bbregister</a>. It is a function to perform within-subject, cross-model registration using a boundary based cost function.</p>
<code>
bbregister --mov 4DfMRI.vol --s subjid --reg register.dat
</code>



<p>The registration result can be checked by using: </p>
<code>
tkregisterfv --mov 4DfMRI.vol --reg register.dat --surfs
</code>
<p>Secondly, map the intensities of the fMRI series to each vertex of the surface by using <a href="https://surfer.nmr.mgh.harvard.edu/fswiki/mri_vol2surf">mri_vol2surf</a>. Please specify your output here as .mgz format, which is a 4D volume file format. It has Nv/R colums, 1 row, R slices, and Nf frames, where Nv is the number of verticies in the output surface, and Nf is the number of frames in the input volume.</p>
<code>
mri_vol2surf [&#60;options>] --src inputfile --out outpufile --srcreg registrationfile --hemi hemisphere
</code>
<p>The mapping result can be visulized by overlaying the output volume file onto its corresponding surface. </p>