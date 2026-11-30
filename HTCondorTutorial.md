
<section id="title-slide">
  <h3 class="title"> HTCondor on the CITA Clsuter </h3>

  <div class="column" style="height: 200px;">
  <div> Vera Delfavero (she/her) </div>
  <div> Canadian Institute for Theoretical Astrophysics </div>
  <div> University of Toronto </div>
  <div> <a href=https://github.com/xevra/cita-htc-tutorial target="_blank">
    <img src=./images/QR.png style="height: 200px"></a>
  </div>

</section>

---

### Outline

<div>
<ol>
  <li> High performance computing </li>
  <li> The CITA Cluster </li>
  <li> Why use HTCondor? </li>
  <li> HTCondor jobs </li>
  <li> HTCondor DAGs </li>
  <li> HTCondor core utilities </li>
  <li> How do I write HTCondor jobs and dags? </li>
  <li> How to cheat! </li>
</ol>
</div>

---

### High performance computing

#### Computing hardware

<div>
  <img src=images/computer_parts.gif height=600px>
</div>

---

### High Performance Computing

#### Distributed computing

<div>
  <img src=images/compute_cluster.png height=600px>
</div>

---

### The CITA Cluster
#### CITA's 187 new compute nodes

<div>
  <ul>
    <li> 2 × Intel Xeon Gold 6148 processors at 2.40 GHz </li>
    <li> 20 physical cores per processor </li>
    <li> 40 physical CPU cores per node </li>
    <li> 80 logical CPUs per node </li>
    <li> 192 GiB of RAM per node </li>
  </ul>
</div>

---
### The CITA Cluster
#### Login nodes and Filesystems

<div>
  <ul>
    <li> The CITA cluster has several login nodes you can connect to.
    </li>
    <li> Most login nodes share a small home directory
    (<code>/home/[username]</code>) which can store about 10 GB. </li>
    <li> You can store nearly a terabyte in
    <code>/fs/lustre/scratch2/[username]</code> before anybody starts to pay
    attention. </li>
    <li> All of the different nodes (computers) in CITA's compute network
    can access this filesystem. </li>
  </ul>
</div>

---
### The CITA Cluster
#### Accessing the submit node (p1)

<div>
  <ul>
    <li> On your worksatation (laptop), run
    <code> ssh-keygen -t ed25519 -f ~/.ssh/cita_ed25519 </code></li>
    <li> Run <code>cat ~/.ssh/cita_ed25519.pub</code>, and copy the contents to
    your clipboard. </li>
    <li> Login to the CITA gateway node (<code>[username]@gw.cita.utoronto.ca</code>).</li>
    <li> Open <code>~/.ssh/authorized_keys</code> in your favorite text editor
    (nano, vi, vim, emacs, etc...) </li>
    <li> On a new line, paste your public key. </li>
  </ul>
</div>

---
### The CITA Cluster
#### Accessing the submit node (p2)

<div> On your workstation, open <code>~/.ssh/config</code>
and write:
<pre><code>
HOST cita
        HOSTNAME gw.cita.utoronto.ca
        USER [username]

HOST ricky2
        HOSTNAME ricky2.cita.utoronto.ca
        ProxyJump cita
        USER [username]
        IdentityFile ~/.ssh/cita_ed25519
</code></pre>
Then try to login with <code> ssh ricky2</code>.
</div>

---
### The CITA Cluster
#### Getting set up
<div>
  <ul>
    <li> You want to create a symbollic link so that you don't
    have to type out <code>/fs/lustre/scratch2/[username]</code>
    as frequently. </li>
    <li> <code>ln -s /fs/lustre/scratch2/[username] ~/scratch2</code></li>
  </ul>
</div>
---
### The CITA Cluster
#### Software environment

<div>
  <ul>
    <li> Don't use <code>module load python</code> </li>
    <li> Don't use <code>module load miniconda</code> </li>
    <li> Install micromamba as a user:
      <code>"${SHELL}" <(curl -L micro.mamba.pm)</code></li>
    <li> Put it in <code>~/scratch2/micromamba</code>. </li>
    <li> Use conda commands by writing in <code>~/.bashrc</code>
    with the following on a new line: <code>alias conda=micromamba</code>
    </li>
    <li> Remember to <code>source ~/.bashrc</code> </li>
  </ul>
</div>

---
### Why HTCondor?
#### What is HTCondor?
<div>
  <ul>
    <li> job scheduler like slurm or PBS </li>
    <li> The submit node handles a queue of jobs submitted by different
    users, executed in roughly the order they were submitted in. </li>
    <li> The job scheduler sends jobs to compute nodes! </li>
  </ul>
</div>

---
### Why HTCondor?
#### Okay, but why HTCondor?
<div>
  <ul>
    <li> HTCondor was created to manage computer networks
        without a shared filesystem
        (filesystems like <code>/fs/lustre/scratch2</code>).
    </li>
    <li> HTCondor is used on the Open Science Grid (OSG)
        and the LIGO computing clusters.
    </li>
  </ul>
</div>

---
### Why HTCondor?
#### Okay, but why should I use HTCondor on the CITA cluster?
<div>
  <ul>
    <li> Most of the 187 new compute nodes are available through PBS </li>
    <li> 16 of the compute nodes are available through HTCondor </li>
    <li> PBS jobs cannot run on the HTCondor nodes and 
    HTCondor jobs cannot run on the PBS nodes. </li>
    <li> Nobody who already knows PBS will want to learn
    HTCondor, so those nodes are usually idle.
    Free compute! Yay!</li>
    <li> One node is already about 10 times as powerful as your
    brand new macbook. </li>
  </ul>
</div>

---
### HTCondor jobs
#### An OSG-style job
---
### HTCondor jobs
#### An CITA Cluster job
---
### HTCondor DAGs
#### What is a DAG?
---
### HTCondor DAGs
#### How do I write an HTCondor DAG?
---
### HTCondor core utilities
#### condor_q
--- 
### How do I write HTCondor jobs and dags?
#### xev-condor
---
### How to cheat!
#### htcrun
---
### How to cheat!
#### How does it work?
---

## Thank You!
