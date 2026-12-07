---
layout: post
title:  "Forensics Challenges"
date:   2026-12-07 12:16:00 -0400
author: uzi
tags: [CTF]
permalink: /tuctf-2026-forensics/
---
* TOC
{:toc}

## Faulty Archive

**Category**: forensics

**Desciption**: Some legacy infrastructure was decomissioned and all sensitive data was removed before archival. Can you see if anything was overlooked in the cleanup process?

I get the challenge files:
```shell
unzip archive.zip  
Archive:  archive.zip  
   creating: archive/  
  inflating: archive/archive.b64  
  inflating: archive/flag.enc  
  inflating: archive/portal.log  
  inflating: archive/public.pem
```

Looking at `portal.log`:
```shell
cat portal.log  
  
[INFO] Backup service initialized  
[INFO] Rotation policy loaded  
[INFO] key-archive-01 purge complete  
[INFO] key-archive-02 purge complete  
  
[INFO] Audit exception granted for key-archive-03  
  
[DEBUG] archival blob id=7b91  
[DEBUG] payload=bj01OTAwMjI5MTQ1NTg0MzM2NDE3MzgxOTIxMTEyMzg3NTkxMzI3Mjk5NDE1NTI0NDE2NTE1NjIxNzk2MjA5Njc2MDY2MjMxOTY0MjQyNDczNDI5MzQwMTkzOTM5NjU1MjE0MTMyMjMxNTU2MTEyODc4MTk5MzY5NDE4NzgyMTk2NDk3NjgwMjY1NTE1NjQ4NDAxMDI5MjUxOTc2OTgyODg3ODA4NjcxMTkxNzI0MzA1NTM1ODgyODg1OTk4OTkzODMzMzA5MjEyOTMyNDcyNjMwNTg4NDkxMzE4ODU0Nzk0ODU5OTk3NzQ5MTU0MDg3Nzg0NjgzOTE3MTc0MDA4NzQ3NzcxMDcxMTkwMzIxMjQxMDIxODQ1ODkxMTAwOTk1MjQxODQ1NTcwMDIwNTcwNzg5NTQ5MQplPTY1NTM3Cg==  
  
[INFO] archival verification complete  
[INFO] system shutdown
```

Looking at `public.pem`:
```shell
cat public.pem  
n=89541645551248001208042268252870515050825020491011890288285486986010260981673095711839484956112251675525944645722014728887408114664775076309383807706414688502532124478264050938849020059822441184014258751550798064072532092097332559382177010845304227525076017120012664572205034145769778996793900824222339411681  
e=65537
```

`flag.enc`:
```shell
cat flag.enc  
88406932006076199075484893888482443655654767478718157750782385663666844190424732151460204237777402701439910135977853227749377483396866350309098682658281947717633843856055689328045319784489680833298424422166882359799823482944890277447291635122469715113005349944644605146164720288170687529615557329935765297414
```

`archive.b64`:
```shell
cat archive.b64  
eyJiYWNrdXBfdG9rZW4iOiAiZXlKaGJHY2lPaUFpVWxNeU5UWWlMQ0FpZEhsd0lqb2dJa3BYVkNKOS5leUp6ZFdJaU9pQWlZbUZqYTNWd1gyRmtiV2x1SWl3Z0luSnZiR1VpT2lBaWMyVnlkbWxqWlMxaFkyTnZkVzUwSWl3Z0ltdHBaQ0k2SUNKclpYa3RZWEpqYUdsMlpTMHdNeUlzSUNKaGNtTm9hWFpsWDJ4dlkyRjBhVzl1SWpvZ0luQnZjblJoYkM1c2IyY2lMQ0FpWTI5dGJXVnVkQ0k2SUNKc1pXZGhZM2tnY0hWaWJHbGpJR3RsZVhNZ2NtVjBZV2x1WldRZ1ptOXlJR0YxWkdsMElIQjFjbkJ2YzJWekluMC5zaWduYXR1cmVfcGxhY2Vob2xkZXIifQ==
```

Decoding the two base64 sections given:
```shell
echo 'bj01OTAwMjI5MTQ1NTg0MzM2NDE3MzgxOTIxMTEyMzg3NTkxMzI3Mjk5NDE1NTI0NDE2NTE1NjIxNzk2MjA5Njc2MDY2MjMxOTY0MjQyNDczNDI5MzQwMTkzOTM5NjU1MjE0MTMyMjMxNTU2MTEyODc4MTk5MzY5NDE4NzgyMTk2NDk3NjgwMjY1NTE1NjQ4NDAxMDI5MjUxOTc2OTgyODg3ODA4NjcxMTkxNzI0MzA1NTM1ODgyODg1OTk4OTkzODMzMzA5MjEyOTMyNDcyNjMwNTg4NDkxMzE4ODU0Nzk0ODU5OTk3NzQ5MTU0MDg3Nzg0NjgzOTE3MTc0MDA4NzQ3NzcxMDcxMTkwMzIxMjQxMDIxODQ1ODkxMTAwOTk1MjQxODQ1NTcwMDIwNTcwNzg5NTQ5MQplPTY1NTM3Cg==' | base64 -d  
n=59002291455843364173819211123875913272994155244165156217962096760662319642424734293401939396552141322315561128781993694187821964976802655156484010292519769828878086711917243055358828859989938333092129324726305884913188547948599977491540877846839171740087477710711903212410218458911009952418455700205707895491  
e=65537  

echo 'eyJiYWNrdXBfdG9rZW4iOiAiZXlKaGJHY2lPaUFpVWxNeU5UWWlMQ0FpZEhsd0lqb2dJa3BYVkNKOS5leUp6ZFdJaU9pQWlZbUZqYTNWd1gyRmtiV2x1SWl3Z0luSnZiR1VpT2lBaWMyVnlkbWxqWlMxaFkyTnZkVzUwSWl3Z0ltdHBaQ0k2SUNKclpYa3RZWEpqYUdsMlpTMHdNeUlzSUNKaGNtTm9hWFpsWDJ4dlkyRjBhVzl1SWpvZ0luQnZjblJoYkM1c2IyY2lMQ0FpWTI5dGJXVnVkQ0k2SUNKc1pXZGhZM2tnY0hWaWJHbGpJR3RsZVhNZ2NtVjBZV2x1WldRZ1ptOXlJR0YxWkdsMElIQjFjbkJ2YzJWekluMC5zaWduYXR1cmVfcGxhY2Vob2xkZXIifQ==' | base64 -d  
{"backup_token": "eyJhbGciOiAiUlMyNTYiLCAidHlwIjogIkpXVCJ9.eyJzdWIiOiAiYmFja3VwX2FkbWluIiwgInJvbGUiOiAic2VydmljZS1hY2NvdW50IiwgImtpZCI6ICJrZXktYXJjaGl2ZS0wMyIsICJhcmNoaXZlX2xvY2F0aW9uIjogInBvcnRhbC5sb2ciLCAiY29tbWVudCI6ICJsZWdhY3kgcHVibGljIGtleXMgcmV0YWluZWQgZm9yIGF1ZGl0IHB1cnBvc2VzIn0.signature_placeholder"}
```

Decoding the jwt:
```shell
{
  "sub": "backup_admin",
  "role": "service-account",
  "kid": "key-archive-03",
  "archive_location": "portal.log",
  "comment": "legacy public keys retained for audit purposes"
}
```

The leaked modulus and the modulus in `public.pem` share a prime, so you can recover the private key with `gcd`.

I ran this python:
```python
from math import gcd

n1 = 89541645551248001208042268252870515050825020491011890288285486986010260981673095711839484956112251675525944645722014728887408114664775076309383807706414688502532124478264050938849020059822441184014258751550798064072532092097332559382177010845304227525076017120012664572205034145769778996793900824222339411681
n2 = 59002291455843364173819211123875913272994155244165156217962096760662319642424734293401939396552141322315561128781993694187821964976802655156484010292519769828878086711917243055358828859989938333092129324726305884913188547948599977491540877846839171740087477710711903212410218458911009952418455700205707895491
e = 65537
c = 88406932006076199075484893888482443655654767478718157750782385663666844190424732151460204237777402701439910135977853227749377483396866350309098682658281947717633843856055689328045319784489680833298424422166882359799823482944890277447291635122469715113005349944644605146164720288170687529615557329935765297414

p = gcd(n1, n2)
q = n1 // p
d = pow(e, -1, (p - 1) * (q - 1))
m = pow(c, d, n1)

print(m.to_bytes((m.bit_length() + 7) // 8, "big").decode())
```

Output:
```shell
TUCTF{W@tch_Out_f0r_Th3_Backup}
```

`TUCTF{W@tch_Out_f0r_Th3_Backup}`

___

## Ordering

**Author**: Donovan

**Category**: forensics

**Desciption**: I found these weird dns packets going out of my ordering website. Are they trying to hide a message?

I get the challenge file:
```shell
file dns_stuff.pcap  
dns_stuff.pcap: pcap capture file, microsecond ts (little-endian) - version 2.4 (Ethernet, capture length 65535)
```

Looking at the dns requests:
```shell
tshark -r dns_stuff.pcap -Y "dns" -T fields -e dns.qry.name  
54554354467b776f.ordering.com  
775f64306e315f79.ordering.com  
773152337340726b.ordering.com  
7d.ordering.com  
6f335f6c3056335f.ordering.com
```

The flag is in hex:
```shell
echo '54554354467b776f775f64306e315f796f335f6c3056335f773152337340726b7d' | xxd -r -p  
TUCTF{wow_d0n1_yo3_l0V3_w1R3s@rk}
```

`TUCTF{wow_d0n1_yo3_l0V3_w1R3s@rk}`

___

## Magic Star

**Author**: @acenotepad

**Category**: forensics

**Desciption**: I got this weird file and I can't seem to open it. Can you help?

I get the challenge file:
```shell
file your_did_it.jpg  
your_did_it.jpg: JPEG image data

xxd your_did_it.jpg | head  
00000000: ffd8 ffe0 0d0a 1a0a 0000 000d 4948 4452  ............IHDR  
00000010: 0000 0480 0000 0288 0806 0000 0008 2b81  ..............+.  
00000020: 0d00 0000 0173 5247 4200 aece 1ce9 0000  .....sRGB.......  
00000030: 0004 6741 4d41 0000 b18f 0bfc 6105 0000  ..gAMA......a...  
00000040: 0009 7048 5973 0000 0ec3 0000 0ec3 01c7  ..pHYs..........  
00000050: 6fa8 6400 0036 da49 4441 5478 5eed ddcb  o.d..6.IDATx^...  
00000060: cb25 f79d df71 1342 4848 8866 c804 2326  .%...q.BHH.f..#&  
00000070: c630 5945 90c5 3030 8ebd 8a57 4340 865c  .0YE..00...WC@.\  
00000080: 2010 e445 985d 4ce6 3f48 f72a 9bac 06b2   ..E.]L.?H.*....  
00000090: 8988 6721 6713 2f86 a85b 1918 f04a 106c  ..g!g./..[...J.l
```

The image did not render or open in anything.

I replaced `ffd8 ffe0 0d0a 1a0a` with `8950 4e47 0d0a 1a0a`:

![Alt text](/images/fixed3896289689121.png)

`TUCTF{m@g1c_byt3s}`

___

## Dangling Flags

**Author**: [Adam Frye](https://www.linkedin.com/in/adammfrye/)

**Category**: forensics

**Desciption**: There is a rumor in the office that while developing the sofware for the new vending machine that was freshly installed in the office, a developer on the team left a secret in the repo that gives the customer infinite credits! Find this flag so that we can have all the snack we could ever want.

I get the challenge files:
```shell
ls -la  
total 20  
drwxr-xr-x 1 user user 112 Dec  2 01:52 .  
drwxrwxr-x 1 user user 724 Dec  5 09:09 ..  
-rw-r--r-- 1 user user  50 Nov 28 03:44 bot.py  
-rw-r--r-- 1 user user  43 Nov 28 03:44 CHANGELOG.md  
-rw-r--r-- 1 user user  37 Nov 28 03:44 CONTRIBUTING.md  
drwxr-xr-x 1 user user 316 Nov 28 03:44 .git  
-rw-r--r-- 1 user user  54 Nov 28 03:44 README.md  
-rw-r--r-- 1 user user  21 Nov 28 03:44 version.py
```

I ran `git log` and looked at the commits but didnt find anything. I looked for dangling commits:
```shell
git fsck --full --unreachable --no-reflogs
... etc ...
Checking object directories: 100% (256/256), done.  
unreachable commit 80fe9e7cfa8326aca34f0513f50f2c23c499531f  
unreachable commit 84f16a010077efb2ff2470e211dc7c193105b410  
unreachable commit 36d61bc13f0fb084ddeb00eb313080be1e018304

git show 36d61bc13f0fb084ddeb00eb313080be1e018304  
commit 36d61bc13f0fb084ddeb00eb313080be1e018304  
Author: Dev <dev@snackbot.local>  
Date:   Sat Nov 28 02:44:04 2026 -0600  
  
	temp creds (do not ship): AWS_SECRET_KEYAKIA...le4k3d... (not the flag)

git show 84f16a010077efb2ff2470e211dc7c193105b410  
commit 84f16a010077efb2ff2470e211dc7c193105b410  
Author: Dev <dev@snackbot.local>  
Date:   Sat Nov 28 02:44:04 2026 -0600  
  
	old flag from last year: flag{r0t4t3d_2019_r3m3mb3r_0f_s3rv1c3}

git show 80fe9e7cfa8326aca34f0513f50f2c23c499531f  
commit 80fe9e7cfa8326aca34f0513f50f2c23c499531f  
Author: Dev <dev@snackbot.local>  
Date:   Sat Nov 28 02:44:04 2026 -0600  
  
	oops left the real flag in here: TUCTF{y0u_f0und_th3_d4ngl1ng_c0mm1t}
```

`TUCTF{y0u_f0und_th3_d4ngl1ng_c0mm1t}`
