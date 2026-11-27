<div class="reveal" data-video="small top-right">

<img src="https://upload.wikimedia.org/wikipedia/commons/8/8a/FOSDEM_logo.svg" height="190px" style="float: right; padding-left: 50px;">

### Lernstick as debian-live system:

### 17 years booting (mostly) from flashdrives

<br />
📧 <a href="mailto:joerg.berkel@bfh.ch">joerg.berkel@bfh.ch</a><br />

<table>
<tr>
<a href="https://www.lernstick.ch/" target="_blank"><img src="https://campla.github.io/assets/images/lernstick_logo.svg" width="190px"></a>
<a href="https://www.campla.ch/" target="_blank"><img src="https://www.bfh.ch/.imaging/mte/bfh-theme/image-and-gallery-xxs/dam/bfh.ch/forschung/wirtschaft/Digital-sustainability-lab/lernstick/campla-logo-trans-256x256.png/jcr:content/campla-logo-trans-256x256.png" width="160px"></a>
</tr>
</table>
<small>www.lernstick.ch / www.campla.ch</small>

Note:
Lernstick brought computing in the shape of usb flashdrives to the classrooms: (unmaintained) school laptops and parents' PCs could be used to leverage a personal learning experience. Nowadays it is mainly used to conduct secure examinations permitting the use of applications on students' devices.

Transitioning from DVD to USB boot media, still supporting legacy BIOS aside UEFI Secure Boot, Lernstick also runs on ARM with Apple Silicon. Apart from offering persistence with BTRFS and LUKS-encrytion, immutable images with dm-verity are mainly used. Remote attestation is implemented with keylime using the TPM chip.

**What challenges did we solve, where are we now and what will the future bring?**

In this 20min talk I want to…

- give insights about our customisations
- discuss the architectural structure
- preview our roadmap, ideas and where you could contribute

### devroom: Image-Based Linux and Boot Integrity https://uapi-group.org/conferences/conferences/2027-01-30__fosdem-devroom/

### 20+5min on 2027/01/30, Saturday afternoon

--

### agenda (20min)

- content will be pushed before the presentation
