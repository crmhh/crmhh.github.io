---
layout:     post
title:      "Next Steps Toward ZTNA — Sign-in Frequency Every Time and Universal CAE Device Signals"
subtitle:   "What each of them improves, how they divide the work, and why Private Access needs both."
date:       2099-01-01
draft:      true
author:     "Chris Brumm"
URL:        "/2026/11/Sign-in-Frequency-and-CAE-on-Private-Access/"
tags:
    - Entra
    - Global Secure Access
    - Entra Private Access
    - Continuous Access Evaluation
    - Conditional Access
categories: [ Global Secure Access ]
---

There are a couple of interesting new security features in Global Secure Access, and we are getting closer to Zero Trust Network Access. GSA now also supports device signals in Universal CAE (generally available since 30 October) and the sign-in frequency control (since 1 November, still in preview).

With these two features we are now able to use identity controls to restrict network connections to legacy applications far more tightly than a VPN concentrator ever could. We can enforce per application that (almost) every new access requires a re-authentication, and that a change of a device's state ends sessions.

In this blog post I want to look at why these features matter and how the two work together.

## Two controls on one access token

In Private Access, access to a private application needs an access token. That is also why [a DNS lookup can trigger an MFA prompt](https://chris-brumm.com/2026/07/When-DNS-Lookups-Trigger-MFA/) — name resolution through the private DNS path needs a token just like a TCP connection does.

Both features are tied to that token:

| | Sign-in frequency | Continuous Access Evaluation |
|---|---|---|
| Question | Has enough time passed? | Has something changed? |
| Direction | proactive — refuses to reuse a token past an age | reactive — invalidates a token that is still valid |
| Acts at | the creation of a **new network connection** to a specific app | token **use**, after issuance |
| Mode | **pulled** — the time since auth is only checked at a new connection attempt | **pushed** — an event revokes the token and GSA terminates the session |
| A session already running | **never checked again** — measured >2 h, no prompt | **ended** — tunnels down ~2 min after the signal |

| ![Picture 1: sign-in frequency and Universal CAE on the same access token](/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/images/sif-vs-cae-timeline.svg) |
|:--:|
| *Picture 1: the same access token, checked at two different moments.* |

## Every time strict and the five-minute window

At the same time as the GSA support for sign-in frequency every time, a new control also arrived in Conditional Access: **Every time strict (preview)**. Microsoft's configuration guide is very clear and direct about this control:

> Select **Every time strict (preview)**. The **Every time** option does not apply to Global Secure Access private applications.

Since the documentation does not clearly specify how an existing **Every time** policy affects a private application, my clear advice is to reconfigure the policy if there are any active policies in place.

`Every time strict` is a new control that can be used independently of GSA. Microsoft lists as examples of the intended use cases applications that require a completely new authentication every time sensitive data is accessed, like electronic prescriptions or payment authorizations. They also explicitly point out that this feature shouldn't be used across the board, but only for selected apps. Office 365 applications are specifically cited here as a counterexample.

However, there is one detail that you’ll only notice if you compare the "Conditional Access" page with the "Global Secure Access" page: the check itself has a valid window of **ten seconds**; “Private Access” has a **five-minute window for re-authentication** per application. **In plain terms, this means that with GSA we only get the five-minute window.**

Microsoft has documented this example: a user authenticates at 09:01:15, closes the terminal at 09:01:55, reopens it at 09:03:45 and is *not* prompted. At 09:10:34 they are, because more than five minutes have passed since 09:01:15. Note that the relevant timestamps are from the sign-in instead of the connection.

From the observations in my lab I can confirm that there were prompts for connections opened a little over five minutes after the sign-in, logged with the error `70043` — but no prompts and no log entries in Entra at all for connections opened inside the five-minute window. GSA is evidently checking this time by itself, without consulting Entra.

> 💡 The older session-lifetime article still lists "Microsoft Entra Private Access doesn't support setting sign-in frequency to every time" under Known issues. Unfortunately, Microsoft has published for this a separate documentation page instead of fixing the first one, so now both exist side by side, and there is a risk of ending up on the wrong page.

## Who actually enforces the five minutes

This part was the most instructive for me, and I was on the wrong track for quite a while, because I assumed that sign-in frequency is enforced by Entra in this case as well.

What matters is how long ago the user last authenticated. Entra marks the token, GSA reads that value and enforces it itself: when a new connection to an application is built and the last authentication is more than five minutes old, GSA requires a re-authentication — per application.

> 💡 If you know sign-in frequency from ordinary Conditional Access, this is where Global Secure Access differs. In the usual case the control is evaluated at application access. For a private application, Entra only marks the token and GSA does the checking itself, when a new network connection is built.

Microsoft's Private Access page says it plainly:

> This feature is triggered when a new network connection is established to the protected private application. It doesn't guarantee a fresh prompt for every command, transaction, or patient record.

It follows that a session already in progress is not re-evaluated, because it is simply not a new connection. The configuration guide concedes this in the shape of a test instruction — when it walks you through validating the five-minute window, it tells you to close the connection and *"ensure that the application process which initiated the connection is completely closed (this ensures that the network flow is terminated)"*. You have to terminate the flow for the check to happen at all. I measured this against the shipped control: an established RDP session stayed up for **more than two hours** — more than twenty times the length of the window — without any prompts.

In addition I learned that the authentication frequency requirement is enforced **per application**, not per application segment. A connection to a host in a different segment of the same application will not be prompted within the time window. In my lab I saw a prompt for a connection to a target in a different app 42 seconds after that authentication, while a target in the same app connected silently. This is an important point, and one more reason to publish applications granularly instead of bundling hosts into one.

In my lab the whole re-authentication took between 25 and 29 seconds, but that depends heavily on which authentication methods the user has and on whether they were expecting the prompt.

| ![Picture 2: the sign-in log beside a running session, with nothing in it](/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/images/signin-log-empty-while-session-runs.png) |
|:--:|
| *Picture 2: the sign-in log for the RDP session above, which ran from 16:09 to 18:32. Seven rows at the moment it was established — four refusals, the prompt, the token — and nothing for the two and a half hours it then stayed open. There is no error-code filter on that query: those are all the rows there are.* |

So sign-in frequency governs *starting* work on an application, and Continuous Access Evaluation reaches work already in progress. Re-authentication every time therefore does not remove the need for CAE.

| ![Picture 3: what sign-in frequency reaches on an RDP session, and what it does not](/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/images/rdp-session-sif-vs-cae.svg) |
|:--:|
| *Picture 3: an admin session to a domain controller. New connections are gated, at most once every five minutes and per application. The session already running is never checked by sign-in frequency, and until October no device signal could end it either.* |

Microsoft now documents one more consequence:

> Windows devices joined to an on-premises domain periodically check in with a domain controller, which may trigger a sign in frequency related authentication prompt without an explicit user action.

Background traffic raising an authentication prompt is exactly the effect I described in [the DNS posts](https://chris-brumm.com/2026/08/Private-DNS-Suffix-and-Segment-Hygiene/), and Microsoft now gives it as a reason to prefer per-app segmentation over a broad Quick Access configuration. On Quick Access the control also applies to name resolution.

## Supported clients, and what happens to the others

At the moment, sign-in every time on GSA is only available for Windows clients from version **2.34.222** on. Older Windows clients and all other systems are blocked when the control is enforced for them. So it is important to decide which behaviour you want for those systems, and to exclude break-glass accounts, for example.

The key to adjusting that behaviour is the **Device platforms** condition, and we have these two options:

| Approach | What you get |
|---|---|
| Scope to Windows | macOS, iOS and Android "aren't subject to this policy and can connect if their other access requirements are satisfied" — the application stays reachable from those platforms, without the step-up |
| Leave platforms unscoped | those devices are blocked |

So we have a fail-open or a fail-closed option, and both carry their own risks.

With the first option, a look at the policies can suggest that the measure is effectively implemented. The gap only shows on a closer look at the conditions, or in the logs, where those sign-ins carry the status **Not applied**. The second option carries the risk of locking out individual users or devices.

Which one you want depends heavily on your use case and your implementation strategy. For me this has a parallel to the use of Quick Access: whether you want a gentle rollout, or strong controls early on.

Both variants share a risk that is not entirely obvious, but very relevant in practice: **outdated Windows clients**. The reason is that the Device platforms condition only distinguishes operating systems, not client versions.

To prepare the implementation, Microsoft recommends Report-only mode in Conditional Access and an evaluation of the traffic logs, for which I have queries below. I am sceptical about the first one, since Report-only tells you which users a policy would hit, not which client version they are running.

Interestingly, Universal CAE has the same version dependency and resolves it as a fail-open: it needs the Windows client **1.8.239.0 or later**, and on other platforms it simply *"uses regular access tokens"*.

## Seeing it in your own tenant

Three things I needed while working on this are not in the documentation, so here they are.

**Catching a sign-in frequency event.** To evaluate the sign-ins I use `EntraIdSignInEvents`. In my environment a prompt first shows up as four events with the error code **70043** at the token endpoint, because the token refresh fails, and then with the error code **70046** at the authorize endpoint, because the client now switches to an interactive sign-in. So it is important to filter for both in our query. That is easy to miss, because the canonical AADSTS reference lists only `70043`; `70046` is documented in a different article.

```kusto
let ErrorCodes = externaldata(code: long, Message: string)
    ['https://raw.githubusercontent.com/f-bader/EntraID-ErrorCodes/main/EntraIDErrorCodes.json']
    with (format='multijson');
EntraIdSignInEvents
| where Timestamp > ago(7d)
| where Application startswith "ZTNA Network Access Client"
| where ErrorCode in (70043, 70046)
| mv-apply d = parse_json(AuthenticationProcessingDetails) on (
    where tostring(d.key) == "Is CAE Token"
    | project CaeToken = tostring(d.value)
  )
| extend code = tolong(ErrorCode)
| join kind=leftouter ErrorCodes on code
| project Timestamp, AccountUpn, ResourceDisplayName, EndpointCall, ErrorCode, Message, CaeToken, CorrelationId
| order by Timestamp asc
```

> 💡 The error messages in that query do not come from the log, they come from [Fabian Bader's list of Entra ID error codes](https://cloudbrothers.info/en/entra-id-azure-ad-signin-errors/), published as JSON in [f-bader/EntraID-ErrorCodes](https://github.com/f-bader/EntraID-ErrorCodes) and joined in with those first two lines. It covers far more codes than the canonical reference does, which is why `70046` has a readable description here at all. The messages are templates, so the placeholders `{issueDate}` and `{time}` stay literal — those values are not in the log either.

If you now want to group the events that belong to one prompt, `CorrelationId` is the wrong choice, because that id covers far more than the single prompt: in my tenant 84 of these rows carried only **four** values, one of them spanning four hours and several unrelated re-authentications. `RequestId` and `UniqueTokenId` would be the alternatives, but they do not help here either, since they are issued per request and every row carries its own. They are the right columns for counting and for dropping duplicate rows — I have seen the same `70046` twice under an identical `UniqueTokenId` — but they group nothing. What really helps is grouping by time: the rows of one prompt arrive within about twenty seconds, and the next prompt is at least half a minute away.

This query gives one row per re-authentication, with the number of token requests it took to get through.

```kusto
EntraIdSignInEvents
| where Timestamp > ago(7d)
| where Application startswith "ZTNA Network Access Client"
| where ErrorCode in (70043, 70046)
| distinct Timestamp, AccountUpn, ResourceDisplayName, EndpointCall, ErrorCode, UniqueTokenId
| order by AccountUpn asc, ResourceDisplayName asc, Timestamp asc
| extend Gate = row_window_session(Timestamp, 1h, 30s,
      AccountUpn != prev(AccountUpn) or ResourceDisplayName != prev(ResourceDisplayName))
| summarize Requests = dcount(UniqueTokenId), Codes = make_set(ErrorCode),
            Start    = min(Timestamp),
            Seconds  = datetime_diff('second', max(Timestamp), min(Timestamp))
    by Gate, AccountUpn, ResourceDisplayName
| order by Start asc
```

> 💡 If you only have the Entra diagnostic settings rather than the Defender XDR table, use `ResultType` in `SigninLogs` — but include `AADNonInteractiveUserSignInLogs`, because the client's token requests are non-interactive and will otherwise be missing entirely.

Note that with these queries you only see prompts, and no successful sign-ins or token issuance. For debugging it often makes sense to use a much coarser filter, so that you can tell the difference between a Conditional Access policy that was not applied and a request that never happened.

```kusto
EntraIdSignInEvents
| where Timestamp > ago(1h)
| where Application startswith "ZTNA Network Access Client"
| project Timestamp, ResourceDisplayName, LogonType, ErrorCode, UniqueTokenId, SessionId
| order by Timestamp asc
```

An empty stretch in that output, while connections are being opened, is the mechanism from *Token acquisition, not connections* in its most direct form.

> 💡 A side observation from looking at the logs: as with sign-in frequency, GSA goes its own way for CAE as well. The tokens for Private Access show up in `AuthenticationProcessingDetails` with `Is CAE Token` **false**, and they carry an ordinary access token lifetime of 60 to 90 minutes instead of the long one a CAE-capable token would get. You can see that in the token reuse query against the network logs below.

**Watching a token get reused.** Even with sign-in frequency every time configured, one token is used for several connections — that is what the five-minute window allows. In the `NetworkAccessTraffic` logs we can see it by counting the `ConnectionId` values per `Token3PUniqueId`, as this query shows:

```kusto
NetworkAccessTraffic
| where TimeGenerated > ago(1d)
| where TrafficType == "private"
| where UserPrincipalName =~ "someone@contoso.com"
| summarize Connections = dcount(ConnectionId),
            FirstSeen   = min(ConnectionCreatedTime),
            LastSeen    = max(TimeGenerated)
    by Token3PUniqueId, Token3PIssuedAt, Token3PExpiry
| order by Token3PIssuedAt asc
```

In the `NetworkAccessTraffic` logs I first searched the Entra token id in the `UniqueTokenId` field — the description in the docs looks like it should be the one — and only a full text search in `EntraIdSignInEvents` brought me to the `Token3PUniqueId` field. On the Private Access rows I looked at, `UniqueTokenId` is empty. A nice additional find is that in addition to the token id there are also the `Token3PIssuedAt` and `Token3PExpiry` fields, allowing us to calculate the token lifetimes — I get up to almost 95 minutes, which is above the documented 60 to 90 minutes. My suspicion is that `Token3PIssuedAt` is not the issue time at all, but the token's not-before.

We can see an indication for that if we join the traffic log with the sign-in log over `Token3PUniqueId`:

```kusto
NetworkAccessTraffic
| where TimeGenerated > ago(1d)
| where TrafficType == "private"
| where UserPrincipalName =~ "someone@contoso.com"
| summarize Connections = dcount(ConnectionId),
            FirstSeen   = min(ConnectionCreatedTime),
            LastSeen    = max(TimeGenerated)
    by Token3PUniqueId, Token3PIssuedAt, Token3PExpiry
| join kind=inner EntraIdSignInEvents on $left.Token3PUniqueId == $right.UniqueTokenId
| order by Token3PIssuedAt asc
```

In my lab the matched sign-ins were exactly five minutes after `Token3PIssuedAt`. To be honest, I only noticed that because the timestamps did not match while I was searching for the right token id. Subtract those five minutes and the token lifetime lands exactly in the expected 60 to 90 minutes.

**Auditing client versions before you enable anything.** The configuration guide tells you to "use the Global Secure Access Traffic Logs to validate the versions of GSA client that these users are using". The quickest way there is the **Clients Activity and Status** workbook under **Global Secure Access > Monitor > Workbooks**: its *Active Clients* tab lists every client with its **Agent Version**. Microsoft describes that workbook in a single line and says nothing about its columns, so you only find that out by opening it. For a rollout I would rather have the counts than the rows, and those come from the Log Analytics table:

```kusto
NetworkAccessTraffic
| where TimeGenerated > ago(7d)
| where DeviceCategory == "Client"
| summarize Devices = dcount(DeviceId), Users = dcount(UserPrincipalName), LastSeen = max(TimeGenerated)
    by AgentVersion, DeviceOperatingSystem
| order by AgentVersion asc
```

`AgentVersion` is documented only as "the version of the agent connecting", and it sits among a group of fields that are otherwise about AI agents, so I checked: it carries the Global Secure Access client version, matching the installed build exactly. If you would rather have a second source, or your users are not generating Private Access traffic yet, Defender for Endpoint's software inventory answers the same question from another direction:

```kusto
DeviceTvmSoftwareInventory
| where SoftwareName has "secure_access"
| summarize Devices = dcount(DeviceId) by SoftwareVendor, SoftwareName, SoftwareVersion
| order by SoftwareVersion asc
```

## The device signal in Universal CAE

Universal CAE extends Continuous Access Evaluation to anything reached through Global Secure Access, without the application having to be CAE-aware — an SSH jump box or an old file share is never going to implement OIDC, and here it does not have to. Tokens live 60 to 90 minutes and support near-real-time revocation; the mechanics are in [Token Replay Protection and the Compliant Network Check](https://chris-brumm.com/2026/04/Token-Replay-Protection-and-the-Compliant-Network-Check/).

Until 30 October, it had no device signal — neither classic CAE nor Universal CAE listed a device event. A device that fell out of compliance, got disabled or got deleted did not touch a Global Secure Access session that was already running. Device state was enforced at issuance, which meant the *next* token request was blocked while the current one ran to expiry. That was the gap in the "ZTNA replaces the VPN" story: Conditional Access per application segment is true at the moment of issuance and silent for up to a token lifetime afterwards.

That gap is now closed, and it is generally available. The chain runs from Defender for Endpoint's machine risk score, through an Intune compliance policy that consumes it, into the Entra device state, and from there into CAE. In our lab the user-facing sequence was a toast in the Global Secure Access client followed by the tunnels disconnecting **2 minutes 3 seconds** later. For comparison, revoking a user's refresh tokens produced the same effect with a **2 minute 9 second** gap.

| ![Picture 4: the MDE to Intune to Entra chain, and where it takes effect](/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/images/device-signal-mde-chain.svg) |
|:--:|
| *Picture 4: the detection chain — Defender for Endpoint machine risk, an Intune compliance policy that consumes it, the Entra device state — has worked for years. What changed in October is that the result reaches a session that is already running.* |

The demo below runs that chain end to end. The trigger is a custom detection rule rather than a test file, so nothing is simulated: Defender for Endpoint raises the machine risk, the Intune compliance policy consumes it, the device state changes in Entra, and the Global Secure Access client loses its tunnels. What is worth watching is the gap between the client's notification and the tunnels actually going down — the session keeps working across it.

{{< video "https://github.com/crmhh/crmhh.github.io/raw/refs/heads/main/content/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/videos/CAE-DeviceRisk.mp4" >}}

Two caveats worth knowing. A device with no registered owner does not get device-compliance revocation — that is a documented limitation and it will catch some Hybrid-joined estates. And Microsoft states that the signals are meant to be used together with the corresponding Conditional Access policy; without one, the re-authentication is silent and there is nothing to act on.

One note on novelty: user risk has been in the public Universal CAE signal list since the December 2024 state of the documentation, so of the "new signals" only the device one is genuinely new.

> 💡 The known-limitations page — edited two days *after* this feature shipped — still says Conditional Access policies for Private Access traffic are not supported. Its account of the CAE disconnect, three prompts and a six-minute grace period, reads like a contradiction of the concept page's two minutes. Both are right: **the two minutes are per channel.** On a client with the Private Access and Microsoft 365 profiles connected, a token revoke produced three prompts, at 1:18, 3:13 and 5:17 after the trigger. Across runs I measured that step three times — 1:54, 2:04, 1:48 — so the disconnect stretches with the number of traffic forwarding profiles you run, which is the part neither page states. Which prompt belongs to which channel I could not establish, so the count is a count and not an inventory.

## Summary

Sign-in frequency is attached to token acquisition, so it gates starting work on an application rather than the work itself, at a five-minute granularity you cannot tighten, and per application rather than per application segment. It is Windows-only, it needs the Global Secure Access client 2.34.222 or later, and it denies access below that — audit your client versions and decide the platform question before you enable anything, or the default decides it for you.

Universal CAE is the one that reaches a session already in progress, without interrupting the user as long as nothing is wrong, and since 30 October it knows about devices too.

So: Universal CAE as the default session-security mechanism for Global Secure Access, and sign-in every time used surgically — `Every time strict`, per application, where a fresh authentication at the start of the work is worth the interruption. An administrative jump box is the canonical case. Never as a blanket policy, and never on Quick Access, which is where DNS lives. Used where it belongs, it does exactly what it says. Microsoft's own warning still holds: prompting too often "can affect their productivity and increase the risk of users approving MFA requests they didn't initiate" — though on Private Access the five-minute window caps that for you.

Neither control is complete on its own, and together they are the first time a Private Access session is governed per application both when it starts and while it runs.

| ![Picture 5: three ways to interrupt one access token](/post/2026/Sign-in-Frequency-and-CAE-on-Private-Access/images/sif-cae-combined.svg) |
|:--:|
| *Picture 5: one access token and three ways it stops being good: the clock, an identity event, and — since October — the device. The bottom two panels are the same policy and the same compliance state; what changed is where it takes effect.* |

## Attribution and References

[THANKS] Thanks to … for input, discussion and proofreading — and to [Fabian Bader](https://cloudbrothers.info/) for showing me how to use a full text search properly.

- [Microsoft Learn: Microsoft Entra Private Access sign-in every time (preview)](https://learn.microsoft.com/entra/global-secure-access/concept-private-access-sign-in-every-time)
- [Microsoft Learn: Configure sign-in every time for Microsoft Entra Private Access (preview)](https://learn.microsoft.com/entra/global-secure-access/how-to-configure-sign-in-every-time)
- [Microsoft Learn: Conditional Access adaptive session lifetime policies](https://learn.microsoft.com/entra/identity/conditional-access/concept-session-lifetime) — where **Every time strict (preview)** is specified
- [Microsoft Learn: Configure adaptive session lifetime policies](https://learn.microsoft.com/entra/identity/conditional-access/howto-conditional-access-session-lifetime) — the older article, still carrying the Known issue
- [Microsoft Learn: Universal Continuous Access Evaluation](https://learn.microsoft.com/entra/global-secure-access/concept-universal-continuous-access-evaluation)
- [Microsoft Learn: Known limitations for Global Secure Access](https://learn.microsoft.com/entra/global-secure-access/reference-current-known-limitations)
- [Microsoft Learn: Conditional Access device platform conditions](https://learn.microsoft.com/entra/identity/conditional-access/concept-conditional-access-conditions#device-platforms)
- [Microsoft Learn: NetworkAccessTraffic table reference](https://learn.microsoft.com/azure/azure-monitor/reference/tables/networkaccesstraffic) — the traffic-log columns used in the queries above
- [Fabian Bader: Other Entra ID / Azure AD SignIn errors](https://cloudbrothers.info/en/entra-id-azure-ad-signin-errors/) and [f-bader/EntraID-ErrorCodes](https://github.com/f-bader/EntraID-ErrorCodes)
- [Chris Brumm: When DNS Lookups Trigger MFA (2026)](https://chris-brumm.com/2026/07/When-DNS-Lookups-Trigger-MFA/)
- [Chris Brumm: Private DNS Suffix and Segment Hygiene (2026)](https://chris-brumm.com/2026/08/Private-DNS-Suffix-and-Segment-Hygiene/)
- [Chris Brumm: Token Replay Protection and the Compliant Network Check (2026)](https://chris-brumm.com/2026/04/Token-Replay-Protection-and-the-Compliant-Network-Check/)
- [Chris Brumm: Global Secure Access in Conditional Access (2024)](https://chris-brumm.com/2024/08/06/Global-Secure-Access-in-Conditional-Access/)
