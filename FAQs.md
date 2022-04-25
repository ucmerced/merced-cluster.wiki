# Our Wiki has moved to our newly published documentation page! Please [click here](https://ucmerced.github.io/hpc_docs/#/) to get redirected! 

****How do I make a General Request/Consultation?****
OIT provides general request services or for assessments for individuals and research groups who wish to deploy research computing and advanced cyberinfrastructure techniques (e.g. high-performance computing, visualization, advanced networking and data collaboration, and advanced technology-enhanced workflow development).

You can make a [General Request/Consultation](https://ucmerced.service-now.com/servicehub?id=public_kb_article&sys_id=3c3ee9ff1b67a0543a003112cd4bcb13&form_id=06da3f8edbfc08103c4d56f3ce9619f4) here.

**How do I obtain an account on MERCED cluster?**

You can request a new user account on MERCED cluster [here](https://ucmerced.service-now.com/servicehub?id=public_kb_article&sys_id=643ea9ff1b67a0543a003112cd4bcba3&form_id=280d8bb04f72f6006137d0af0310c7b0). All user accounts on MERCED cluster are associated with that of a faculty PI. The faculty PI should approve that the export control attestation form on file is up-to-date and/or complete a new export control attestation form.

**How do I install software on a CIRT Managed cluster?**
* If the software package or version you need is not available in the list of provided software, you may compile and install it yourself. The recommended location for user-installed software is the <code>$HOME</code> path. 
* If the software installation requires root (sudo) access and/or if you need further assistance installing the software, you can request service [here](https://ucmerced.service-now.com/servicehub?id=public_kb_article&sys_id=b83ee9ff1b67a0543a003112cd4bcbde&form_id=0cb3dca04f7d4300b52ba1618110c7ff).

**How do I change password on research cluster?**
* You can request for changing your password on MERCED/any CIRT managed research cluster by submitting a general research request [here](https://ucmerced.service-now.com/servicehub?id=public_kb_article&sys_id=3c3ee9ff1b67a0543a003112cd4bcb13&form_id=06da3f8edbfc08103c4d56f3ce9619f4).
* Please provide the name (and/or IP address) of the cluster on which you need your password updated.

**Error Logging into research cluster/ error <code>ssh</code>ing into cluster**
* When accessing the research clusters from an off-campus location, please ensure you are logged into [UC Merced VPN](http://https//it.ucmerced.edu/VPN-Installation-Guides) to access your research cluster. VPN allows faculty, students and staff to connect to research computing resources from home or other off campus networks.

* If you still run into errors logging into the cluster, please submit a general research request [here](https://ucmerced.service-now.com/servicehub?id=public_kb_article&sys_id=3c3ee9ff1b67a0543a003112cd4bcb13&form_id=06da3f8edbfc08103c4d56f3ce9619f4).

**My cluster jobs failed with errors, what do I do?**
Cluster jobs can fail for a variety of reasons. But preliminary diagnoses should include ensuring that the...
* job is not exceeding the wall-clock time specified in the job submission script / queue wall-clock limit

<table>

<tbody>

<tr>

<td >Queue</td>

<td >Max Wall Time

</td>

<td >Max Cores

</td>

<td >Description</td>

</tr>

<tr>

<td >std.q</td>

<td >24 hrs.</td>

<td >800</td>

<td >This queue is a general use queue.</td>

</tr>

<tr>

<td >fast.q</td>

<td >4 hrs.</td>

<td >300</td>

<td >This queue is a queue for fast jobs.</td>

</tr>

<tr>

<td >long.q</td>

<td >14 days</td>

<td >200</td>

<td >This queue is a queue for long-running jobs.</td>

</tr>

<tr>

<td >gpu.q</td>

<td >14 days</td>

<td >unlimited</td>

<td >This queue is used to request nodes with available

GPU cards. Some care is required to ensure resource requirements are properly communicated with the scheduler when queueing jobs in the GPU queue. To use this queue, users must first request access from MERCED system administrators via email sent to [helpdesk@ucmerced.edu.](mailto:helpdesk@ucmerced.edu)

</td>

</tr>

</tbody>

</table>

* job is requesting for the right memory and CPU resources on the cluster
* job is finding the right executable on the compute node
* job has the right environment variables set on the compute nodes. You can ensure that using the command: <code>#SBATCH --export=ALL </code>

If your jobs are still failing, then please attend the HPC office hours (**Zoom link**: On MERCED cluster login page; **Time**: Every Friday from 10:30 am to 12 noon PST)  and/or submit a general research request [here](https://ucmerced.service-now.com/servicehub?id=public_kb_article&sys_id=3c3ee9ff1b67a0543a003112cd4bcb13&form_id=06da3f8edbfc08103c4d56f3ce9619f4).

### My jobs are running unusually slow...

* Jobs could run slower than usual for a variety of reasons. But preliminary diagnoses should include ensuring that the  job is requesting for enough memory and CPU resources on the cluster
* If your jobs are still slow, then please attend the HPC office hours (**Zoom link**: On MERCED cluster login page; **Time**: Every Friday from 10:30 am to 12 noon PST)  and/or submit a general research request [here](https://ucmerced.service-now.com/servicehub?id=public_kb_article&sys_id=3c3ee9ff1b67a0543a003112cd4bcb13&form_id=06da3f8edbfc08103c4d56f3ce9619f4).

### My job is not running how I intended it to. How do I cancel the job?

Use <code> scancel < JobID></code> where <code>< JobID></code> is the job allocation number.

### How do I schedule a consultation?

We are happy to help you with any questions/computational needs for you and your research group. You are welcome to attend one of our HPC office hours (**Zoom link**: On MERCED cluster login page; **Time**: Every Friday from 10:30 am to 12 noon PST)  and/or submit a general research request [here](https://ucmerced.service-now.com/servicehub?id=public_kb_article&sys_id=3c3ee9ff1b67a0543a003112cd4bcb13&form_id=06da3f8edbfc08103c4d56f3ce9619f4).

### How do I move Big Data?
* A number of methods allow transferring data in/out of MERCED Cluster. For most cases, we recommend using [SSH-based file transfer commands](https://www.digitalocean.com/community/tutorials/how-to-use-sftp-to-securely-transfer-files-with-a-remote-server), such as <code>scp</code>, <code>sftp</code>, or <code>rsync</code>. They will provide the best performance for data transfers from and to campus.
* Most casual data transfers could be done through the MERCED login node, by pointing your transfer tool to merced.ucmerced.edu.However, for transferring large amounts of data, FIONAs with dedicated bandwidths can be used for scheduled, unattended data transfers. If you are looking to complete a Big Data transfer, please submit a general research request [here](https://ucmerced.service-now.com/servicehub?id=public_kb_article&sys_id=3c3ee9ff1b67a0543a003112cd4bcb13&form_id=06da3f8edbfc08103c4d56f3ce9619f4).

### When/where are the HPC Walk-in Clinic hours?

Bring your laptop, your code and your questions to the clinic and get expert help, right on the spot. Experienced graduate students are encouraged to come help your peers by mentoring them in HPC tips and tricks. Faculty are also welcome to join.
Among others, Sarvani Chadalapaka (HPC Manager) will be available to meet with and help members of the campus research computing community at these sessions.

**WHERE**  <br />Zoom coordinates: On MERCED cluster login page <br />
**WHEN**  <br />
Every Friday from 10:30 am to 12 noon  <br />
**Contact Info**  <br />
cirt@ucmerced.edu  <br />




