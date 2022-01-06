= General Information =

'''Workshop days''' <br>

# TBA: Introduction to R
# TBA:  Introduction to Linux/HPCDay
# TBA:  Introduction to RNA-Seq
# TBA:  Introduction to NGS
# TBA: Introduction to Metagenomics

'''Venue:''' ONLINE.  NOTE: Details, i.e. URL and access codes, for the online workshop will be provided approximately 1 week before each workshop day.

'''Time:''' Sessions begin promptly at 9 am and end at 4:45 pm.

'''Registration:''' You will have to register for each workshop separately. Zoom registration details will be sent to all the attendees prior to the workshop.

If you have any questions please contact us at cribioinfo@uic.edu.

= General guidelines for using Zoom =

On the day of the workshop, all members of the Research Informatics Core will be logged-in as co-hosts for the Zoom event and any one of us will be available to answer questions or provide assistance during the exercises.   The members of RIC will be in communication with each other during the entirety of the workshop and will be able to coordinate assistance to any attendees in need.

To gain attention of the co-hosts or presenter the Zoom application has the capability for an attendee to "raise their hand" or ask a question.  The attached "Tips for using Zoom" has information on how to "raise your hand" or ask a question. For this workshop we would ask that the attendees use these features as follows.

* If you need assistance during one of the exercises, we ask that you use the “raise your hand” feature of Zoom. A member of RIC will contact you via the chat feature that is part of the Zoom event.
** Please do NOT try to contact a RIC member via chat or directly enter a breakout session as they may be assisting another attendee while a different RIC member may be available to provide assistance.
** If needed, the RIC member will create a breakout session during the Zoom meeting for you and a member of RIC to allow for screen sharing. Once assistance has been provided and you no longer require help, please exit the breakout room return to the main Zoom event for the workshop. If you require additional assistance at a later time, please use the “raise your hand” feature again.
* If you have a question during the lecture or exercise portions of the workshop, please use the “Chat” feature of Zoom. Please send all questions to “Everyone”, so any available co-host would be able to answer the question.

In further preparation for the online workshop, please download and install the Zoom application prior to Thursday. This will streamline connecting to the Zoom Event. 

* https://zoom.us/support/download

If you already have Zoom installed on your computer, be sure to update Zoom prior to Wednesday, July 28th. To update the Zoom application, open the application and then click on the icon for your user profile (this would have your initials).  In the menu that appears, select “Check for Updates”.  Follow the dialogs to update your Zoom application, if an update is needed.

If you have any questions please contact us at [mailto:cribioinfo@uic.edu cribioinfo@uic.edu].

== Tips for using Zoom ==

* Raising your hand. Click on the “Raise Hand” button near the bottom of the “Participants” window. Once a panelist has responded to you please “lower your hand” by clicking on the Lower button
[[https://github.com/uic-ric/uic-ric.github.io/blob/master/wiki_images/Zoom_RaiseHand.png|width=400px]]
<br>
After you have “raised your hand” be sure to open the Chat panel as a panelist will likely contact you via chat.
* Providing Feedback. If you find that the pace of instruction is to too fast or too slow, you can use the feedback buttons on the bottom of the participants window. Use “go slower” if you think the pace is too fast and use “go faster” if you think the pace of instruction is too slow.
[[https://github.com/uic-ric/uic-ric.github.io/blob/master/wiki_images/Zoom_feedback.jpg|width=400px]]

= Desktop/Laptop Requirements =

Laptop/desktop computer with at least 4GB RAM. Windows, Mac, or Linux, and high-speed Internet connection.

= External display =

If you have access to an external display, we recommend that you setup your laptop with an external display and extend your desktop so that you can have separate screens for the online workshop and your work, i.e. RStudio or SSH client. Please note. If you do NOT have an external display, you will still be able to fully participate in the workshop. Having an external display is NOT a requirement for the workshop.  The following URLs have instructions for setting up a dual display for different operating systems.
* Window 10: https://support.microsoft.com/en-us/help/4340331/windows-10-set-up-dual-monitors
* Windows 7: https://support.microsoft.com/en-us/help/976064/guided-help-dual-monitor-setup-is-easy-in-windows-7
* macOS: https://support.apple.com/guide/mac-help/use-multiple-displays-mchl7c7ebe08/m​ac 

= Things to install prior to the workshop =

== '''Introduction to R''' ==

==== Install R on your laptop ====
The following are links to installation instructions for R.  We will be using v4 for the workshop. Please use the link that corresponds to the operating system on your laptop.
* Windows: https://cran.rstudio.com/bin/windows/base/    
* MacOS: https://cran.rstudio.com/bin/macosx/
** Note for **Mac M1 users**: we still recommend installing the Intel build of R, which will run fine through Rosetta. You will likely have more success installing packages with this build.
* Linux: It is recommended to install via the package management system for your OS.  If you have any questions, send an email to [mailto:cribioinfo@uic.edu cribioinfo@uic.edu].

If you have an older version of R installed on your laptop please update to v4.  Instructions on updating R can be found at http://public-data.cri.uic.edu/updateR.html

==== Install RStudio ====
Once you have R installed, please install RStudio.  The following link has installation instructions and links to the installers for different operating systems.
* Rstudio: https://www.rstudio.com/products/rstudio/download/#download

==== Install Rtools ====
This is a set of tools that allows R to compile certain packages.  Please use the link that corresponds to the operating system on your laptop.
* Windows: https://cran.rstudio.com/bin/windows/Rtools/
* macOS (install Xcode and GNU Fortran compiler): https://mac.r-project.org/tools/

==== XQuartz (Mac users only) ====
This installs the XQuartz terminal for Mac, which is a necessary external dependency for Cairo, which in turn is used by the ComplexHeatmap package to draw heatmaps.

https://www.xquartz.org

== '''Introduction to Linux/HPC''' ==

==== 2 factor authentication ====

FOR UIC USERS ONLY:
Please - make sure to enable 2 factor authentication (2FA) for your account (https://verify.uillinois.edu).  Also, make sure to have your chosen 2FA device with you on the workshop days. 

NON-UIC USERS: NO ACTION ITEM.

==== Install SSH client ====

Windows <br>
If you have a Windows computer, you will need to install SSH client prior to the workshop.
* We recommend PuTTY: https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
* We recommend WinSCP: https://winscp.net/eng/index.php

Mac  <br>
If you have a MacOS computer, install an SFTP client.  
* We recommend CyberDuck: https://cyberduck.io/

== '''Introduction to RNAseq''' ==

Install R, Rstudio, Rtools, instruction can be found under  "Introduction to R" 

In addition to the above requirements, we also recommend that you install the R packages “edgeR”, “ComplexHeatmap”, and  "biomaRt"  prior to the workshop day.  

To install these packages, open an RStudio session and in the Console window, in the bottom left of RStudio, type the following commands.  If the installation process asks you to “Update all/some/none [a/s/n]:” respond with “n”.
 if (!requireNamespace("BiocManager"))
 install.packages("BiocManager")
 BiocManager::install(c("edgeR", "ComplexHeatmap","biomaRt"), update=F)


== '''Introduction to NGS''' ==

Install the Integrative Genomics Viewer (IGV) prior to the workshop day.  The following link has information for installing on macOS, Windows and Linux platforms.  Choose the option for your operating system and follow the instructions given on this site.

https://software.broadinstitute.org/software/igv/download


== '''Introduction to Metagenomics''' ==

Install R, Rstudio, Rtools, instruction can be found under  "Introduction to R". 

In addition to the above requirements, we also recommend that you install the R packages “edgeR”, “ComplexHeatmap”, "biomformat" and "vegan"  prior to the workshop day.  

To install these packages, open an RStudio session and in the Console window, in the bottom left of RStudio, type the following commands.  If the installation process asks you to “Update all/some/none [a/s/n]:” respond with “n”.
 if (!requireNamespace("BiocManager"))
 install.packages("BiocManager")
 BiocManager::install(c("edgeR", "ComplexHeatmap","biomformat"), update=F)


Install vegan package via CRAN. <br>
If you were asked for a CRAN mirror site, please select one which is close to your location: e.g. “USA (IN)”
 install.packages("vegan")


= Helpful Resources =

== '''Cheatsheets''' ==

We have also gathered a number of cheat-sheets that will be useful for many of our different workshops.  These cheat-sheets are available at 

https://uofi.box.com/v/ricworkshops-cheatsheets

== '''Tutorials''' ==

We have also prepared tutorial videos describing, e.g., using SFTP clients to download data from a server. These may be useful to review prior to the workshops, in particular the Linux/HPC day, and may serve as a reference after the workshops as well. You can find a listing of these tutorials here:

https://wiki.cri.uic.edu/index.php/Tutorials
