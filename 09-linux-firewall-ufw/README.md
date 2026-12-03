# Building a Firewall on My Linux Machine with ufw

A firewall is a guard at the door that decides which visitors get in. In this lab I set up Ubuntu's simple firewall tool, `ufw`, wrote my own rules, and then tested it from the outside to check it really blocked what I told it to block. The part I liked most was proving it both ways: blocked, then allowed.

## What I used
- Ubuntu on WSL2 (running on Windows 11)
- `ufw` for the firewall
- A tiny web server on port 8080 as the thing to protect
- Windows PowerShell with `Test-NetConnection` to test from outside the VM

## Getting ufw installed
I started by checking the firewall status:

```
sudo ufw status
```

It answered "command not found", so ufw wasn't installed on my Ubuntu yet. That's a small, official Ubuntu tool, so I installed it:

```
sudo apt update
sudo apt install ufw -y
```

`sudo` asks for my Linux password. I typed it only inside the Ubuntu window, and it doesn't show as you type, which is normal. After the install, `sudo ufw status` said **inactive**. The firewall was installed but switched off, which is what I expected.

## Writing the guest list
Before turning it on, I set the rules:

```
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
```

- **Deny incoming** blocks every visitor unless I list them.
- **Allow outgoing** still lets my VM reach out. The firewall remembers connections that my VM started, so the replies come back in.
- **Allow 22/tcp** puts SSH on the guest list.

The allow rule printed two lines, "Rules updated" and "Rules updated (v6)". That's one rule covering both IPv4 and IPv6.

On a remote server you have to allow SSH *before* turning the firewall on, or you can lock yourself out. I was working in the local Ubuntu window, so I was safe, but it's a good habit to remember.

## Blocking a port and turning it on
For practice, I blocked port 8080, a common alternative web port, and then switched the firewall on:

```
sudo ufw deny 8080/tcp
sudo ufw enable
```

It asked "Command may disrupt existing connections. Proceed?" and I answered `y`. Then I checked the result with `sudo ufw status verbose`:

| Line | What it means |
|---|---|
| Status: active | The guard is on duty |
| Default: deny (incoming), allow (outgoing) | Strangers are blocked, my outgoing traffic is free |
| 22/tcp ALLOW IN | SSH is on the guest list |
| 8080/tcp DENY IN | 8080 is explicitly blocked |
| the (v6) lines | The same rules for IPv6 |

With default deny, 8080 would have been blocked anyway. The explicit rule was for practice, but it also taught me something real: rules are checked from top to bottom, and the **first match wins**.

## Testing it for real
A firewall you haven't tested is just a hope, so I tested it from outside.

1. In Ubuntu I started a tiny web server on port 8080 and left it running: `python3 -m http.server 8080`
2. In a second Ubuntu window I got my VM's address with `hostname -I`. It was **172.31.154.137**.
3. From Windows PowerShell, I knocked on the blocked door:
   ```
   Test-NetConnection 172.31.154.137 -Port 8080
   ```

Before running it I predicted that the connection would be denied, and that's what happened:

- `TcpTestSucceeded : False`. The TCP connection to 8080 was blocked.
- `PingSucceeded : True`. Ping still worked, because ufw allows basic ping by default. The VM was alive, but the door was locked.
- `SourceAddress : 172.31.144.1` was Windows' address on the WSL network, the same one I saw in my first lab.

A failed test can mean "blocked" or "nothing is listening". Here the server was definitely running, so the firewall was the cause.

## Opening the door (the control test)
To be sure, I proved the opposite too. In the second Ubuntu window:

```
sudo ufw delete deny 8080/tcp
sudo ufw allow 8080/tcp
```

I deleted the old deny rule first, because the firewall checks rules from the top and the old deny would have won over a new allow. Then I ran the same PowerShell test again, and this time it showed `TcpTestSucceeded : True`.

| Rule on 8080 | Test result |
|---|---|
| DENY | False |
| ALLOW | True |

Those two experiments are the core of how a firewall works.

## Cleaning up
I didn't want to leave a test door open:

1. In the window running the web server, I pressed **Ctrl + C** to stop it.
2. I removed the test rule: `sudo ufw delete allow 8080/tcp`
3. I checked with `sudo ufw status`, and only `22/tcp ALLOW` was left.

I left `ufw` switched on, because a default-deny firewall is a good setting to keep.

## Screenshots
![ufw status verbose](ufw-status-verbose.png)
![ufw status verbose](ufw-status-verbose1.png)
![Test-NetConnection with 8080 blocked](test-8080-blocked.png)
![Test-NetConnection with 8080 allowed](test-8080-allowed.png)

## What I took away from this
- A firewall works from a default policy plus rules. Default deny for incoming traffic is the safest start.
- Rules are checked top to bottom, and the first match wins. That's why I deleted the old deny before adding the allow.
- On a remote server, allow SSH before enabling the firewall, or you can lock yourself out.
- One `ufw` rule covers both IPv4 and IPv6.
- Always test from outside, and test both the blocked case and the allowed case.
- "Connection failed" can mean blocked or nothing listening, so check that the service is actually running.
- Clean up test rules and test servers when you're done.

## Cleanup
I stopped the test web server, deleted the 8080 rule, and confirmed only the SSH rule remained. No cloud resources were created, so there was no billing risk.
