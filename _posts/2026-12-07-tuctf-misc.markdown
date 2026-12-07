---
layout: post
title:  "Misc Challenges"
date:   2026-12-07 12:16:00 -0400
author: uzi
tags: [CTF]
permalink: /tuctf-2026-misc/
---
* TOC
{:toc}

## Print Bait Ooh Ha Ha!

**Author**: [TheCyberAstronaut](https://github.com/TheCyberAstronaut)

**Category**: misc

**Desciption**: An employee at a fortune 100 company has been periodically visiting the companies 3D printing lounge the past week. The companies security team was tipped that this individual may be a possible insider threat trying to exfiltrate company secrets to its competitor across the street. We need your help in finding out what this employee was doing on one of the identified printers.

`nc chal.tuctf.com 30003`

Connecting to the challenge server:
```shell
nc chal.tuctf.com 30003  
start  
echo: Marlin 2.1.2  
```

At first I looked up `Marlin 2.1.2` and found this CVE and exploit script: [CVE-2026-56111](https://github.com/intelseclab/poc-archive/blob/master/pocs/hardware/2026-07-05_cve-2026-56111-marlin-m421-oob-write/exploit.c)

I wasnt able to do much with this CVE so I went and found some documentation for the printer and I found a list of G-code commands: [https://marlinfw.org/docs/gcode/M023.html](https://marlinfw.org/docs/gcode/M023.html)

`M20` listed the files on the sd card:
```shell
echo "M20" | nc chal.tuctf.com 30003  
start  
echo: Marlin 2.1.2  
Begin file list  
Wrench.GCO  
3dbenchy.GCO  
rocky.GCO  
PROJ_HAILMARY_REV_15c.GCO  
PROJ_ELROND_v3.GCO  
HSG_ENCL_v3_FINAL.GCO  
End file list  
ok
```
There was 6 files.

I downloaded `Wrench.GCO` and didnt find anything. I ran this to download the rest:
```shell
for f in PROJ_HAILMARY_REV_15c.GCO PROJ_ELROND_v3.GCO HSG_ENCL_v3_FINAL.GCO 3dbenchy.GCO rocky.GCO; do
  ( printf "M23 $f\nM24\n" | timeout 1800 nc chal.tuctf.com 30003 > "FULL_$f" ) &
done
wait
```
`M23` selects a file and `M24` starts the print and outputs the full G-code. 

I didnt find the flag in any of the files. I went to [https://drawcad.org/gcode-viewer](https://drawcad.org/gcode-viewer) to look at what the files were printing. I found the flag in 3 parts:

![Alt text](/images/hsgstartofflag.png)

![Alt text](/images/elrondmiddleofflag.png)

![Alt text](/images/hailmaryendofflag.png)

`tuctf{r3DW1r3_r360117H_Pr1N7}`
