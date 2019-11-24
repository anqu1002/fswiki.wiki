<p>In order to visualize a cortical parcellation in FreeSurfer, you need to either use an exist atlas or to create your own atlas for reference.  Before starting, please make sure that the volume you labeled is already registered with your subject space.</p>


&nbsp;
<h4>Use existing atlas in FreeSurfer</h4>
<p>There are three atlases included in FreeSurfer: Desikan-Killiany Atlas, DKT Atlas and Destrieux Atlas. They are saved in <samp>$FREESURFER_HOME/average/</samp> folder with gcs format, where gcs denotes Gaussian Classifier Surface Atlas.</p>


&nbsp;
<h4>Create your own atlas</h4>
<p>First of all, you need to manually label a volume. It can be carried out directly on surface models in tksurfer or volume models in tkmedit and then sampled onto surfaces by using <a href="https://surfer.nmr.mgh.harvard.edu/fswiki/mris_sample_parc">mris_sample_parc</a>, resulting in your own customized annotation file.</p>
<code>
mris_sample_parc [options] &#60;subject name> &#60;hemi> &#60;parc name> &#60;output annot>
</code>
<p>Secondly, use the <a href="https://surfer.nmr.mgh.harvard.edu/fswiki/mris_ca_train">mris_ca_train</a> to create a cortical parcellation atlas from one or a set of annotated subjects. This builds probablistic information estimated from mannual labeled annotated sunjects.</p>
<code>
mris_ca_train [options] &#60;hemi> &#60;canonsurf> &#60;annotfile> &#60;subject1> [subject2 ...] &#60;outputfile>
</code>



&nbsp;
<h4>Assign labels to surface vertices</h4>
<p>When the atlas is ready, you can automatically assign a neurianatomical label to each cortical surface vertex by using <a href="https://surfer.nmr.mgh.harvard.edu/fswiki/mris_ca_label">mris_ca_label</a>.</p>
<code>
mris_ca_label [options] &#60;subject> &#60;hemi> &#60;canonsurf> &#60;classifier> &#60;outputfile>
</code>


&nbsp;
<h4>Visualization</h4>
<p>Now you can visualize your parcellation result in every FreeSurfer GUI. Basic step is firstly load your surface and then overlay an annotation file on it.</p>
