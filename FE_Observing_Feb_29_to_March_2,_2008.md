``` text


The "HORSEFLY" Run - 3
-----------------------
Feb 29-Mar 2 2008

OBSERVING BABYSITTING
 Start @ 19h00 on 29 Feb: Andrew, Peter
 19h00 29 Feb - 19h00 1 Mar: Peter
 19h00 1 Mar - 19h00 2 Mar: Andrew
 19h00 2 Mar - 09h00 3 Mar: Griffin

POINTING PLAN
 10 min 0329 ; fold + check
 go to horseshoe north.
 copied
  cp -a ../../22/flyeye/Horseshoe.csh ./Horseshoe.csh
  cp -a ../../22/flyeye/SouthPointing.csh ./SouthPointing.csh

DISKS
 write to /lordoftheflies/dataarchive/20080229 directly (5.2 TB Available)

OBSERVING

 ** Februrary 29: Peter and Andrew *****************

 Walshing turned off at 19:01
 ataephem -v PSRB0329+54
 atatrackephem \
    1A,1C,1D,1E,1F,1G,1J,1K,2A,2B,2C,2F,2G,2H,2H,2J,2K,2L,3C,3D,3E,3G,4F,4J,4K,4L,5B,5C,5E,5H PSRB0329+54.ephem
 atagetskyfreq a
   1430.0004000000008
 did 1min diagnostic run -- 19:10:02
 results didn't appear on website, logged into 192.58.221.98 to check out,
 zero packets received from ibobs, realized we forgot to run setup script

 ran ibob setup script ./setup.sh -- 19:15:15

 ran 1min diagnostic run -- 19:20:00
  43-AA and 39-BB have VERY low signal (~0-5 ibob scale)
  strong band edge rfi in 47-BB
  hydrogen clearly present in many IFs

 noticed problem with antenna 3G pointing error. (ataasciistatus -l)
  3g reports:
  ant36 Running PSRB0329_54 313.36,64.02    -283.36,-24.01  24.2
  18.0|18.0 0.0|0.1

 began 10 minute psr0329 run ~19:23:00 20080229/psrb0329+54-10minrun.log
  pointing commands above
  finished 19:35:00, 0 packets lost, 1.5% buffer usage.

 initiated horseshoe north pointing via horseshoe.csh on obs@user1 19:36:00

 Ran ataasciistatus -l, and noticed that antenna 3g had not changed from
 PSRB0329+54 to AzEl. Looked at command to point antennas for PSR0329+54,
 which was taken from the 22 Feb notes, and sure enough it contained
 3g. Looked at Horseshoe.csh, and it *does not* contain 3g. We're not sure why
 this is the case, but we're not taking any action.

 19:43 - ataasciistatus -l reports that all antennas (not 3g) have zero error.

 19:45 - starting 61 hour run.
   nohup ./launch.sh &
   tail -f nohup.out

 19:47 - Looked at first 1 min diagnostic run on website:
         g47-B still has large RFI on either sides of the band
         all IFs appear
         g39-B, g43-A are still really low

 ** February 29: Peter goes solo ******************

 21:13 - Checked in to see how it was going; website not updating. However, the appropriate log files
 have been created on lordoftheflies, and the last hour's run (data_54526.15732...log) was 34G, so it
 appears that at least the data is being received at the correct rate. The
 data_err file reported no packet loss.

 22:50 - Checked in again. So far, so good. Latest 58 min run had 0 packet
 losses.

 Saturday 1 March
 ----------------

 00:17 - Rick notifies us that antenna 3g is under software control to stay
 motionless to prevent a collision. We should not attempt to move 3g.

 01:55 - The run still seems to be going fine. The latest file, data_54526.36388...log was the
 correct size and also reported 0 packet loss.

 04:54 - Runs have been progressing well. The issue with the website not
 working was resolved after I spoke with Andrew - it was necessary to restart
 Grace on the web server. Once I did this, the plots appeared, and they all
 seemed reasonable. Gulp has not been reporting any packet losses.

 06:24 - Website died again. Grace restart fixed it again. Otherwise, all is
 well.

 19:05 - Everything has gone fine today. Andrew fixed the website so that
 updates don't get "stuck". The bandpasses all look about the same (with g47-B
 still looking strange at the edges). There haven't been any problems with
 gulp.

 *** Handover observing babysitting to Andrew from Peter.



WEB RESULTS
 Added 58 minute data run error logs to web at 192.58.221.98/flyseye.  Data
 Error logs from 58-minute-runs are bold links.

 *** Handover observing babysitting to Griffin from Andrew.

March 2

 08:31 - Observing run ended after 60 hours, turning Walsh switching back on

March 5, Joeri

 Copying data to USB disks
   ls -1rt /lordoftheflies/dataarchive/20080229/ | awk '{print "gzip -c --fast   /lordoftheflies/dataarchive/20080229/"$1" >   /media/UCB_JOERI_03/scratch/"$1".gz ; touch -r    /lordoftheflies/dataarchive/20080229/"$1"    /media/UCB_JOERI_03/scratch/"$1".gz;"}' | csh -f
   Two 500GB drives with Feb29 data to Berkeley for storage on tape robot
```