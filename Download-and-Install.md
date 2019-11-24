<p>FreeSurfer 6.0 is available on its <a href="https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall">download and install</a> webpage.</p>

<p>In order to run FreeSurfer, there are some system requirements:</p>
<ul>
<li>Operating System: Linux, macOS</li>
<li>Processor Speed: 2GHz at least</li>
<li>RAM: 8GB recommended</li>
<li>Size of installation package: 10GB</li>
<li>Typical size of a processed subject: 300MB</li>
</ul>






&nbsp;
<h4>Installation and Configuration</h4>
<p>Open a terminal on your computer. Install the software by uncompressing the contents of the .tar.gz file somewhere you want:</p>
<code>
tar -C /path/to/software -xzvf freesurfer_packages.tar.gz
</code>

<p>Define an environment variable called <samp>FREESURFER_HOME</samp> which is set to the location FreeSurfer was installed. Then source the setup script:</p>
<ul>
<p><i>Linux:bash</i></p>
<code>
export FREESURFER_HOME=/path/to/software/freesurfer
source $FREESURFER_HOME/SetUpFreeSurfer.sh
</code>

<p><i>Linux:tcsh</i></p>
<code>
setenv FREESURFER_HOME /path/to/software/freesurfer
source $FREESURFER_HOME/SetUpFreeSurfer.sh
</code>

<p><i>Mac</i></p>
<code>
export FREESURFER_HOME=/path/to/software/freesurfer
source $FREESURFER_HOME/SetUpFreeSurfer.sh
</code>
<p>If done correctly, you should see output similar to this:</p>
<p>
<code>
Setting up environment for FreeSurfer/FS-FAST (and FSL)
</code>
</p>
<p>
<code>
FREESURFER_HOME /usr/local/freesurfer
</code>
</p>
<p>
<code>
FSFAST_HOME     /usr/local/freesurfer/fsfast
</code>
</p>
<p>
<code>
FSF_OUTPUT_FORMAT nii
</code>
</p>
<p>
<code>
SUBJECTS_DIR    /usr/local/freesurfer/subjects
</code>
</p>
<p>
<code>
MNI_DIR         /usr/local/freesurfer/mni
</code>
</p>
</ul>


<p><b><i>Note that:</i></b></p>
<ul>
<li>Everytime open a new terminal, you need to do this.</li>
<li>You can also create a shell script file to add the code. Run the file everytime you open a new terminal.</li>
</ul>





&nbsp;
<h4>Location of your subject data</h4>
<p>FreeSurfer requires an environment variable called SUBJECTS_DIR.
This is the directory where your subject data and its coorresponding outputs computed from FreeSurfer are stored. By default, the subject data will be store in <samp>$FREESURFER_HOME/subjects</samp> directory. In order to avoid confusion when you are dealing with more than one input data, set your own <kbd>SUBJECTS_DIR</kbd> directory everytime when you deal with a new input data.</p>

<p><i>Linux:bash</i></p>
<code>
export SUBJECTS_DIR=&#60;path to subject data>
</code>

<p><i>Linux:tcsh</i></p>
<code>
setenv SUBJECTS_DIR &#60;path to subject data>
</code>
