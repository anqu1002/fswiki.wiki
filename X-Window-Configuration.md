
<p>Here I run the freesurfer in a remote server and display it on a local machine. If you install the freesurfer on your computer instead of a remote server, skip this page.</p>

&nbsp;
<h4>Remote X Connection</h4>
<p>Open a terminal on your local computer and use the following command to check if your computer disabled the remote X connection:</p>
<code>
grep -r “nolisten tcp” /etc/
</code>
<p>If this sentence shows up somewhere in your computer, it means that your computer disabled the remote X connection for the security reason. Linux system usually disabled the connection by default.</p>

<p>In Ubuntu 14.04 and later, in order to enable the remote X connection, you need to configure the a display manager called lightdm.  </p>
<p>First of all, check if there is a file called <samp>lightdm.conf</samp> under the path: <samp>/etc/lightdm/</samp>.  If there isn't, copy the file <samp>lightdm.conf.gz</samp> from the folder <samp>/usr/share/doc/lightdm/</samp> to the folder <samp>/etc/lightdm</samp> and uncompress it. </p>
<p>Secondly, find the <samp>xserver-allow-tcp=false</samp>, uncomment it and edit it to <samp>xserver-allow-tcp=true </samp> in the <samp>lightdm.conf</samp> file. </p>
<p> Finally, restart the system and recheck the remote X connection in your local computer with the command mentioned above.</p>


&nbsp;
<h4>Safety Certificate</h4>
<p>After successfully configuring the remote X connection, you can set the safety cetificate on your local computer.</p> 
<p>Open a terminal on your local computer. Authorize the remote server to access to your computer by using the following command:</p>
<code>
Xhost +&#60;remoteServerIPAdress>
</code>
<p>Next login to the remote server from your computer by using ssh:</p>
<code>
ssh -X usrname@serveripaddress
</code>
<p>Then set the environment variable DISPLAY on the remote server:</p>
<code>
export DISPLAY=:0.0
</code>




&nbsp;
<h4>X11Forwarding</h4>
<p>X11 forwarding is a mechanism that allows a user to start up remote applications but forward the application display to your local machine.</p>
<p>Open a terminal on the remote server. Check if the X11Forwarding is enabled by using the following command:</p>
<code>
more /etc/ssh/sshd_config
</code>
<p>If the X11Forwarding is disabled, modify it to yes.</p>

<p>Now you have finished the X window configuration. In the future, everytime you use a remote window, please to login the remote computer by:</p>
<code>
ssh -X usrname@serveripaddress
</code>
<p>or</p>
<code>
ssh -Y usrname@serveripaddress
</code>